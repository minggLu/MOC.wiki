#### 1) starts at /usr/lib/python2.7/site-packages/nova/api/openstack/compute/contrib/volumes.py
  line 388: `def create(self, req, server_id, body)`

  --> line 415: `device = self.compute_api.attach_volume(context, instance, volume_id, device)`

  the code of def create()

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

  **compute_api from nova.compute.API()**

#### 2) Above calls nova/compute/api.py 
  line 2782: `def attach_volume(self, context, instance, volume_id, ...)` which calls 

  --> line 2747: `def _attach_volume(self, context, instance, volume_id, device, disk_bus, device_type)`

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

  **compute_rpcapi from nova.compute.rpcapi**

#### 3) Above calls nova/compute/rpcapi.py 
  line 340: `def attach_volume(self, ctxt, instance, volume_id, mountpoint, bdm=None)`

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

  send message request to queuing system 
 
  send message 'attach_volume' and the kw (spec of the vm and volume) to 'topic consumer' (workers)

#### 4) Above method calls nova/compute/manager.py 
  message reaches manager

  line 4156: `def attach_volume(self, context, volume_id, mountpoint, instance, bdm=None)`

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

  --> line 4169: def _attach_volume(self, context, instance, bdm)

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

  ----> line 4176: bmd.attach(context, instance, self.volume_api, self.driver, do_check_attach=False, do_driver_attach=True)

##### 4.1) 4160: bdm = block_device_obj.BlockDeviceMapping.get_by_volume_id(context, volume_id)
  method calls **nova/objects/block_device.py**

  line 124: `def get_by_volume_id(cls, context, volume_id, instance_uuid=None, expected_attrs=None)`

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

  --> line 128: db_bdm = db.block_device_mapping_get_by_volume_id(context, volume_id, _expected_cols(expected_attrs))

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

  --> line 138: return cls._from_db_object(context, cls(), db_bdm, expected_attrs=expected_attrs)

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

##### 4.2) driver_bdm = driver_block_device.DriverVolumeBlockDevice(bdm) 
 method calls **nova/virt/block_device.py**

 transform driver block device to driver volume block device 

 line 181: class DriverVolumeBlockDevice(DriverBlockDevice)
      
#### 5) above method calls nova/virt/block_device.py 
  line 222: def attach(self, context, instance, volume_api, virt_driver, do_check_attach=True, do_driver_attach=False)

  line 246: virt_driver.attach_volume(context, connection_info, instance, self['mount_device'], disk_bus=self['disk_bus'], device_type=self['device_type'], encryption=encryption)  

    volume = volume_api.get(context, self.volume_id)
    volume_id = volume['id']
    context = context.elevated()

    connector = virt_driver.get_volume_connector(instance)
    connection_info = volume_api.initialize_connection(context, volume_id, connector)

    if do_driver_attach:
        encryption = encryptors.get_encryption_metadata(context, volume_api, volume_id, connection_info)
        try:
            virt_driver.attach_volume(context, connection_info, instance, self['mount_device'], disk_bus=self['disk_bus'], device_type=self['device_type'], encryption=encryption)
    except Exception: # pylint: disable=W0702
        with excutils.save_and_reraise_exception():
            LOG.exception(_("Driver failed to attach volume " "%(volume_id)s at %(mountpoint)s"), {'volume_id': volume_id, 'mountpoint': self['mount_device']}, context=context,      
                             instance=instance)
            volume_api.terminate_connection(context, volume_id, connector)
    self['connection_info'] = connection_info

    mode = 'rw'
    if 'data' in connection_info:
        mode = connection_info['data'].get('access_mode', 'rw')
    volume_api.attach(context, volume_id, instance['uuid'], self['mount_device'], mode=mode)

##### 5.1) above method calls nova/virt/libvirt/driver.py 
  line 1141: def get_volume_connector(self, instance)

  gets ip and host from nova.conf and set initiator, wwnns, and wwpns 

##### 5.2) above method calls nova/volume/cinder.py 
  line 269: def initialize_connection(self, context, volume_id, connector)

    return cinderclient(context).volumes.initialize_connection(volume_id, connector)

###### 5.2.1) cinderclient = cinder rest api handler, the above method calls cinder/volume/api.py     
  line 432: def initialize_connection 

    return self.volume_rpcapi.i-nitialize_connection(context, volume, connector)

  cinder/volume/rpcapi.py line 116: 

    def initialize_connection(...) 
        cctxt = self.client.prepare(server=volume['host'])
        return cctxt.call(ctxt, 'initialize_connection', volume_id=volume['id'], connector=connector)

###### 5.2.2) cctxt.call calls cinder/volume/manager.py 
  line 741: def initialize_connection() 

  line 803: conn_info = self.driver.initialize_connection(volume, connector)

###### 5.2.3) above calls cinder/volume/drivers.py which calls cinder/volume/drivers/block_device.py 
  line 64: def initialize_connection(self, volume, connector)

#### 6) Above method calls nova/virt/libvirt/driver.py
  line 1210: def attach_volume(self, context, connection_info, instance, mountpoint, disk_bus=None, device_type=None, encryption=None)

  default driver type libvirt unless specified in ComputeManager class in nova/compute/manager.py line 597 
