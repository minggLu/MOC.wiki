#### 1) starts at /usr/lib/python2.7/site-packages/nova/api/openstack/compute/contrib/volumes.py
  --> line 388: `def create(self, req, server_id, body)`
  
  ----> line 415: `device = self.compute_api.attach_volume(context, instance, volume_id, device)`

  ------> `compute_api` from `nova.compute.API()` (see 2)

the code

    """Attach a volume to an instance."""
    context = req.environ['nova.context']
    authorize(context)
    authorize_attach(context, action='create')

    if not self.is_valid_body(body, 'volumeAttachment'):
        raise exc.HTTPUnprocessableEntity()
    try:
        volume_id = body['volumeAttachment']['volumeId']
    except KeyError:
        msg = _("volumeId must be specified.")
        raise exc.HTTPBadRequest(explanation=msg)
    device = body['volumeAttachment'].get('device')

    self._validate_volume_id(volume_id)

    LOG.audit(_("Attach volume %(volume_id)s to instance %(server_id)s ""at %(device)s"),{'volume_id': volume_id,'device': device,'server_id': server_id},context=context)

    try:
        instance = self.compute_api.get(context, server_id,want_objects=True)
        device = self.compute_api.attach_volume(context, instance,volume_id, device)
    except exception.NotFound:
        raise exc.HTTPNotFound()
    except exception.InstanceIsLocked as e:
        raise exc.HTTPConflict(explanation=e.format_message())
    except exception.InstanceInvalidState as state_error:
        common.raise_http_conflict_for_instance_invalid_state(state_error,'attach_volume')

    # The attach is async
    attachment = {}
    attachment['id'] = volume_id
    attachment['serverId'] = server_id
    attachment['volumeId'] = volume_id
    attachment['device'] = device

    # NOTE(justinsb): And now, we have a problem...
    # The attach is async, so there's a window in which we don't see
    # the attachment (until the attachment completes). We could also
    # get problems with concurrent requests. I think we need an
    # attachment state, and to write to the DB here, but that's a bigger
    # change.
    # For now, we'll probably have to rely on libraries being smart

    # TODO(justinsb): How do I return "accepted" here?
    return {'volumeAttachment': attachment}

#### 2) Above calls nova/compute/api.py 
  --> line 2782: `def attach_volume(self, context, instance, volume_id, ...)`  

  ----> which calls line 2747: `def _attach_volume(self, context, instance, volume_id, device, disk_bus, device_type)`

  ------> which calls `compute_rpcapi` from `nova.compute.rpcapi` (see 3)

  ------> and block_device_obj from nova.object.block_object (see 4.1, 4.1.1, 4.1.2)

  the code for `def _attach_volume()`

    2747     def _attach_volume(self, context, instance, volume_id, device,
    2748                        disk_bus, device_type):
    2749         """Attach an existing volume to an existing instance.
    2750 
    2751         This method is separated to make it possible for cells version
    2752         to override it.
    2753         """
    2754         # NOTE(vish): This is done on the compute host because we want
    2755         #             to avoid a race where two devices are requested at
    2756         #             the same time. When db access is removed from
    2757         #             compute, the bdm will be created here and we will
    2758         #             have to make sure that they are assigned atomically.
    2759         device = self.compute_rpcapi.reserve_block_device_name(
    2760             context, device=device, instance=instance, volume_id=volume_id,
    2761             disk_bus=disk_bus, device_type=device_type)
    2762         volume_bdm = block_device_obj.BlockDeviceMapping.get_by_volume_id(
    2763             context, volume_id)
    2764         try:
    2765             volume = self.volume_api.get(context, volume_id)
    2766             self.volume_api.check_attach(context, volume, instance=instance     )      
    2767             self.volume_api.reserve_volume(context, volume_id)
    2768             self.compute_rpcapi.attach_volume(context, instance=instance,
    2769                     volume_id=volume_id, mountpoint=device, bdm=volume_bdm)
    2770         except Exception:
    2771             with excutils.save_and_reraise_exception():
    2772                 volume_bdm.destroy(context)
    2773    
    2774         return device
    2775 
    2776     @wrap_check_policy
    2777     @check_instance_lock
    2778     @check_instance_state(vm_state=[vm_states.ACTIVE, vm_states.PAUSED,
    2779                                     vm_states.STOPPED, vm_states.RESIZED,
    2780                                     vm_states.SOFT_DELETED],
    2781                           task_state=[None])
    2782     

  - line 2782: `def attach_volume(self, context, instance, volume_id, ...)`  
    - which calls line 2747: `def _attach_volume(self, context, instance, volume_id, device, disk_bus, device_type)`
      - which calls `compute_rpcapi` from `nova.compute.rpcapi` (see 3)
      - and block_device_obj from nova.object.block_object (see 4.1, 4.1.1, 4.1.2)

  - line 2765, 2766, 2767 calls volume_api which is the way nova interacts with cinder volumes 
    - they do get information, checks attach, and reserve spots but not creating a volume
    - looks like the operation is mainly handled by nova 

#### 3) Above calls nova/compute/rpcapi.py 

  --> line 340: `def attach_volume(self, ctxt, instance, volume_id, mountpoint, bdm=None)`

  ---->send message request to queuing system 
    
  ----> send message 'attach_volume' and the kw (spec of the vm and volume) to 'topic consumer' (workers)
    
  ----> using rpc.cast() operation (see 4)

     340     def attach_volume(self, ctxt, instance, volume_id, mountpoint, bdm=None):
     341         # NOTE(ndipanov): Remove volume_id and mountpoint on the next major
     342         # version bump - they are not needed when using bdm objects.
     343         version = '3.16'
     344         kw = {'instance': instance, 'volume_id': volume_id,
     345               'mountpoint': mountpoint, 'bdm': bdm}
     346         if not self.client.can_send_version(version):
     347             # NOTE(russellb) Havana compat
     348             version = self._get_compat_version('3.0', '2.0')
     349             kw['instance'] = jsonutils.to_primitive(
     350                     objects_base.obj_to_primitive(instance))
     351             del kw['bdm']
     352         cctxt = self.client.prepare(server=_compute_host(None, instance),
     353                 version=version)
     354         cctxt.cast(ctxt, 'attach_volume', **kw)


#### 4) Above method calls nova/compute/manager.py 
  --> message reaches manager

  --> line 4156: `def attach_volume(self, context, volume_id, mountpoint, instance, bdm=None)`

  ----> line 4160 calls nova/objects/block_device.py (4.1)
    
  ----> line 4162 calls nova/object/block_device.py class DriverVolumeBlockDevice class, transfer the driver block device into driver volume block device (4.2)

  --> attach_volume() calls _attach_volume() (see step 5)

    4152     @object_compat
    4153     @wrap_exception()
    4154     @reverts_task_state
    4155     @wrap_instance_fault
    4156     def attach_volume(self, context, volume_id, mountpoint,
    4157                       instance, bdm=None):
    4158         """Attach a volume to an instance."""
    4159         if not bdm:
    4160             bdm = block_device_obj.BlockDeviceMapping.get_by_volume_id(
    4161                     context, volume_id)
    4162         driver_bdm = driver_block_device.DriverVolumeBlockDevice(bdm)
    4163         try:
    4164             return self._attach_volume(context, instance, driver_bdm)
    4165         except Exception:
    4166             with excutils.save_and_reraise_exception():
    4167                 bdm.destroy(context)
    4168 

##### 4.1) 4160: bdm = block_device_obj.BlockDeviceMapping.get_by_volume_id(context, volume_id)
  method calls **nova/objects/block_device.py**

  --> line 124: `def get_by_volume_id(cls, context, volume_id, instance_uuid=None, expected_attrs=None)`

  ----> line 128: calls nova/db/api.py to get block device mapping (4.1.1)
    
  ----> line 138: calls nova/object/block_device.py function _from_db_object(4.1.2)

    123     @base.remotable_classmethod
    124     def get_by_volume_id(cls, context, volume_id,
    125                          instance_uuid=None, expected_attrs=None):
    126         if expected_attrs is None:
    127             expected_attrs = []
    128         db_bdm = db.block_device_mapping_get_by_volume_id(
    129                 context, volume_id, _expected_cols(expected_attrs))
    130         if not db_bdm:
    131             raise exception.VolumeBDMNotFound(volume_id=volume_id)
    132         # NOTE (ndipanov): Move this to the db layer into a
    133         # get_by_instance_and_volume_id method
    134         if instance_uuid and instance_uuid != db_bdm['instance_uuid']:
    135             raise exception.InvalidVolume(
    136                     reason=_("Volume does not belong to the "
    137                              "requested instance."))
    138         return cls._from_db_object(context, cls(), db_bdm,
    139                                    expected_attrs=expected_attrs)
    140 

  get block device mapping from database 

###### 4.1.1) 128: db_bdm = db.block_device_mapping_get_by_volume_id(context, volume_id, _expected_cols(expected_attrs))

  get block device object by volume id     
 
  Above method calls **nova/db/api.py**

  ----> line 1194: `return IMPL.block_device_mapping_get_by_volume_id(context, volume_id, columns_to_join)`

    1194 def block_device_mapping_get_by_volume_id(context, volume_id,
    1195         columns_to_join=None):
    1196     """Get block device mapping for a given volume."""
    1197     return IMPL.block_device_mapping_get_by_volume_id(context, volume_id,
    1198             columns_to_join)
    1199 

  ------> IMPL = db_api.DBAPI

  Above method calls **nova/openstack/common/db/api.py** - class DBAPI 

    # A DB backend module should implement a method named 'get_backend' which takes no arguments. The method can return any object that implements DB API methods.

###### 4.1.2) 138: return cls._from_db_object(context, cls(), db_bdm, expected_attrs=expected_attrs)

  ----> line 64:  def _from_db_object(context, block_device_obj, db_block_device, expected_attrs=None)

     63     @staticmethod
     64     def _from_db_object(context, block_device_obj,
     65                         db_block_device, expected_attrs=None):
     66         if expected_attrs is None:
     67             expected_attrs = []
     68         for key in block_device_obj.fields:
     69             if key in BLOCK_DEVICE_OPTIONAL_ATTRS:
     70                 continue
     71             block_device_obj[key] = db_block_device[key]
     72         if 'instance' in expected_attrs:
     73             my_inst = instance.Instance()
     74             instance.Instance._from_db_object(
     75                     context, my_inst, db_block_device['instance'])
     76             block_device_obj.instance = my_inst
     77 
     78         block_device_obj._context = context
     79         block_device_obj.obj_reset_changes()
     80         return block_device_obj

##### 4.2) 4162: driver_bdm = driver_block_device.DriverVolumeBlockDevice(bdm) 
 method calls **nova/virt/block_device.py**

  --> line 181: class DriverVolumeBlockDevice(DriverBlockDevice)
    
  ----> looks like this class handles all the driver function implementation 
    
  ----> attach() see step 6
 
#### 5) in nova/compute/manager.py 

  --> line 4169: `def _attach_volume(self, context, instance, bdm)`
    
  ----> line 4176: bmd.attach(context, instance, self.volume_api, self.driver, do_check_attach=False, do_driver_attach=True) (step 6)

    4169     def _attach_volume(self, context, instance, bdm):
    4170         context = context.elevated()
    4171         LOG.audit(_('Attaching volume %(volume_id)s to %(mountpoint)s'),
    4172                   {'volume_id': bdm.volume_id,
    4173                   'mountpoint': bdm['mount_device']},
    4174                   context=context, instance=instance)
    4175         try:
    4176             bdm.attach(context, instance, self.volume_api, self.driver,
    4177                        do_check_attach=False, do_driver_attach=True)
    4178         except Exception:  # pylint: disable=W0702
    4179             with excutils.save_and_reraise_exception():
    4180                 LOG.exception(_("Failed to attach %(volume_id)s "
    4181                                 "at %(mountpoint)s"),
    4182                               {'volume_id': bdm.volume_id,
    4183                                'mountpoint': bdm['mount_device']},
    4184                               context=context, instance=instance)
    4185                 self.volume_api.unreserve_volume(context, bdm.volume_id)
    4186 
    4187         info = {'volume_id': bdm.volume_id}
    4188         self._notify_about_instance_usage(
    4189             context, instance, "volume.attach", extra_usage_info=info)
    4190 


  
#### 6) above method calls nova/virt/block_device.py 
  --> calls the DriverVolumeBlockDevice attach() function 
  
  --> line 222: def attach(self, context, instance, volume_api, virt_driver, do_check_attach=True, do_driver_attach=False)
    
  ----> line 246: virt_driver.attach_volume() calls nova/virt/libvirt/driver.py (step 7)

    221     @update_db
    222     def attach(self, context, instance, volume_api, virt_driver,
    223                do_check_attach=True, do_driver_attach=False):
    224         volume = volume_api.get(context, self.volume_id)
    225         if do_check_attach:
    226             volume_api.check_attach(context, volume, instance=instance)
    227 
    228         volume_id = volume['id']
    229         context = context.elevated()
    230 
    231         connector = virt_driver.get_volume_connector(instance)
    232         connection_info = volume_api.initialize_connection(context,
    233                                                            volume_id,
    234                                                            connector)
    235         if 'serial' not in connection_info:
    236             connection_info['serial'] = self.volume_id
    237         self._preserve_multipath_id(connection_info)
    238 
    239         # If do_driver_attach is False, we will attach a volume to an instance
    240         # at boot time. So actual attach is done by instance creation code.
    241         if do_driver_attach:
    242             encryption = encryptors.get_encryption_metadata(
    243                 context, volume_api, volume_id, connection_info)
    244 
    245             try:
    246                 virt_driver.attach_volume(
    247                         context, connection_info, instance,
    248                         self['mount_device'], disk_bus=self['disk_bus'],
    249                         device_type=self['device_type'], encryption=encryption)
    250             except Exception:  # pylint: disable=W0702
    251                 with excutils.save_and_reraise_exception():
    252                     LOG.exception(_("Driver failed to attach volume "
    253                                     "%(volume_id)s at %(mountpoint)s"),
    254                                   {'volume_id': volume_id,
    255                                    'mountpoint': self['mount_device']},
    256                                   context=context, instance=instance)
    257                     volume_api.terminate_connection(context, volume_id,
    258                                                     connector)
    259         self['connection_info'] = connection_info
    260 
    261         mode = 'rw'
    262         if 'data' in connection_info:
    263             mode = connection_info['data'].get('access_mode', 'rw')
    264         volume_api.attach(context, volume_id, instance['uuid'],
    265                           self['mount_device'], mode=mode)
    266 

##### 6.1) line 231 from (6) calls nova/virt/libvirt/driver.py 
  --> line 1141: def get_volume_connector(self, instance)
    
  ----> getting information from nova.conf and writing them into connector and passing it back to attach_volume(), gets ip and host from nova.conf and set initiator, wwnns, and wwpns 

    1162         connector = {'ip': CONF.my_ip,
    1163                      'host': CONF.host}
    1164 
    1165         if self._initiator:
    1166             connector['initiator'] = self._initiator
    1167 
    1168         if self._fc_wwnns and self._fc_wwpns:
    1169             connector["wwnns"] = self._fc_wwnns
    1170             connector["wwpns"] = self._fc_wwpns
    1171 
    1172         return connector
    1173 

##### 6.2) line 232 from (6) calls nova/volume/cinder.py 
  --> line 269: def initialize_connection(self, context, volume_id, connector)
    
  ----> call cinder api through cinderclient to initialize connection 

    return cinderclient(context).volumes.initialize_connection(volume_id, connector)

###### 6.2.1) the above method calls cinder/volume/api.py     
  --> cinderclient = cinder rest api handler
  
  --> line 432: def initialize_connection 

    return self.volume_rpcapi.initialize_connection(context, volume, connector)

  ------> volume_rpcapi --> cinder/volume/rpcapi.py line 116: 

    def initialize_connection(...) 
        cctxt = self.client.prepare(server=volume['host'])
        return cctxt.call(ctxt, 'initialize_connection', volume_id=volume['id'], connector=connector)

###### 6.2.2) cctxt.call calls cinder/volume/manager.py 
  --> line 741: def initialize_connection() 
    
  ----> line 803: conn_info = self.driver.initialize_connection(volume, connector)

###### 6.2.3) above calls cinder/volume/driver.py which calls cinder/volume/drivers/block_device.py 

     64     def initialize_connection(self, volume, connector):
     65         if connector['host'] != volume['host']:
     66             return super(BlockDeviceDriver, self). \
     67                 initialize_connection(volume, connector)
     68         else:
     69             return {
     70                 'driver_volume_type': 'local',
     71                 'data': {'device_path': self.local_path(volume)},
     72             }
     73 

#### 7) after all the substeps in 6), call nova/virt/libvirt/driver.py
  line 1210: def attach_volume(self, context, connection_info, instance, mountpoint, disk_bus=None, device_type=None, encryption=None)

    1210     def attach_volume(self, context, connection_info, instance, mountpoint,
    1211                       disk_bus=None, device_type=None, encryption=None):
    1212         instance_name = instance['name']
    1213         virt_dom = self._lookup_by_name(instance_name)
    1214         disk_dev = mountpoint.rpartition("/")[2]
    1215         bdm = {
    1216             'device_name': disk_dev,
    1217             'disk_bus': disk_bus,
    1218             'device_type': device_type}
    1219 
    1220         # Note(cfb): If the volume has a custom block size, check that
    1221         #            that we are using QEMU/KVM and libvirt >= 0.10.2. The
    1222         #            presence of a block size is considered mandatory by
    1223         #            cinder so we fail if we can't honor the request.
    1224         data = {}
    1225         if ('data' in connection_info):
    1226             data = connection_info['data']
    1227         if ('logical_block_size' in data or 'physical_block_size' in data):
    1228             if ((CONF.libvirt.virt_type != "kvm" and
    1229                  CONF.libvirt.virt_type != "qemu")):
    1230                 msg = _("Volume sets block size, but the current "
    1231                         "libvirt hypervisor '%s' does not support custom "
    1232                         "block size") % CONF.libvirt.virt_type
    1233                 raise exception.InvalidHypervisorType(msg)
    1234 
    1235             if not self.has_min_version(MIN_LIBVIRT_BLOCKIO_VERSION):
    1236                 ver = ".".join([str(x) for x in MIN_LIBVIRT_BLOCKIO_VERSION])
    1237                 msg = _("Volume sets block size, but libvirt '%s' or later is      "
    1238                         "required.") % ver
    1239                 raise exception.Invalid(msg)
    1240 
    1241         disk_info = blockinfo.get_info_from_bdm(CONF.libvirt.virt_type, bdm)
    1242         conf = self.volume_driver_method('connect_volume',
    1243                                          connection_info,
    1244                                          disk_info)
    1245         self.set_cache_mode(conf)
    1246 
    1247         try:
    1248             # NOTE(vish): We can always affect config because our
    1249             #             domains are persistent, but we should only
    1250             #             affect live if the domain is running.
    1251             flags = libvirt.VIR_DOMAIN_AFFECT_CONFIG
    1252             state = LIBVIRT_POWER_STATE[virt_dom.info()[0]]
    1253             if state in (power_state.RUNNING, power_state.PAUSED):
    1254                 flags |= libvirt.VIR_DOMAIN_AFFECT_LIVE
    1255 
    1256             # cache device_path in connection_info -- required by encryptors
    1257             if 'data' in connection_info:
    1258                 connection_info['data']['device_path'] = conf.source_path
    1259 
    1260             if encryption:
    1261                 encryptor = self._get_volume_encryptor(connection_info,
    1262                                                        encryption)
    1263                 encryptor.attach_volume(context, **encryption)
    1264 
    1265             virt_dom.attachDeviceFlags(conf.to_xml(), flags)
    1266         except Exception as ex:
    1267             if isinstance(ex, libvirt.libvirtError):
    1268                 errcode = ex.get_error_code()
    1269                 if errcode == libvirt.VIR_ERR_OPERATION_FAILED:
    1270                     self.volume_driver_method('disconnect_volume',
    1271                                               connection_info,
    1272                                               disk_dev)
    1273                     raise exception.DeviceIsBusy(device=disk_dev)
    1274 
    1275             with excutils.save_and_reraise_exception():
    1276                 self.volume_driver_method('disconnect_volume',
    1277                                           connection_info,
    1278                                           disk_dev)

  default driver type libvirt unless specified in ComputeManager class in nova/compute/manager.py line 597 
