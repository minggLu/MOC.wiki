#### 1) starts at /usr/lib/python2.7/site-packages/nova/api/openstack/compute/contrib/volumes.py 
  * method `create()` in class `VolumeController`
    * 

code:

    216     @wsgi.serializers(xml=VolumeTemplate)
    217     @wsgi.deserializers(xml=CreateDeserializer)
    218     def create(self, req, body):
    219         """Creates a new volume."""

Blah: get infomation for volume type, metadata, snapshot, size, availablitiy zone

here creates the new volume from volume api (2)

    247         try:
    248             new_volume = self.volume_api.create(
    249                 context,
    250                 size,
    251                 vol.get('display_name'),
    252                 vol.get('display_description'),
    253                 snapshot=snapshot,
    254                 volume_type=vol_type,
    255                 metadata=metadata,
    256                 availability_zone=availability_zone
    257                 )
    258         except exception.InvalidInput as err:
    259             raise exc.HTTPBadRequest(explanation=err.format_message())
    260 
    261         # TODO(vish): Instance should be None at db layer instead of
    262         #             trying to lazy load, but for now we turn it into
    263         #             a dict to avoid an error.
    264         retval = _translate_volume_detail_view(context, dict(new_volume))
    265         result = {'volume': retval}
    266 
    267         location = '%s/%s' % (req.url, new_volume['id'])
    268 
    269         return wsgi.ResponseObject(result, headers=dict(location=location))

#### 2) calls nova/volume/cinder.py
  * method calls `nova.volume.API` class
    * which calls cinderclient (3)

code:

    283     def create(self, context, size, name, description, snapshot=None,
    284                image_id=None, volume_type=None, metadata=None,
    285                availability_zone=None):
    286 
    287         if snapshot is not None:
    288             snapshot_id = snapshot['id']
    289         else:
    290             snapshot_id = None
    291 
    292         kwargs = dict(snapshot_id=snapshot_id,
    293                       display_name=name,
    294                       display_description=description,
    295                       volume_type=volume_type,
    296                       user_id=context.user_id,
    297                       project_id=context.project_id,
    298                       availability_zone=availability_zone,
    299                       metadata=metadata,
    300                       imageRef=image_id)
    301 
    302         try:
    303             item = cinderclient(context).volumes.create(size, **kwargs)
    304             return _untranslate_volume_summary_view(context, item)
    305         except cinder_exception.BadRequest as e:
    306             raise exception.InvalidInput(reason=unicode(e))

#### 3) calls cinder/volume/api.py
  * I think from here on it's the same path as cinder create api call
  * line 178: `flow_engine = create_volume.get_flow` (4) 
    * create_volume from cinder.volume.flows.**api**

code:

    134     def create(self, context, size, name, description, snapshot=None,
    135                image_id=None, volume_type=None, metadata=None,
    136                availability_zone=None, source_volume=None,
    137                scheduler_hints=None, backup_source_volume=None):
    138 

Blah: checks if volume_type is valid and availability zone is valid 

    161         create_what = {
    162             'context': context,
    163             'raw_size': size,
    164             'name': name,
    165             'description': description,
    166             'snapshot': snapshot,
    167             'image_id': image_id,
    168             'raw_volume_type': volume_type,
    169             'metadata': metadata,
    170             'raw_availability_zone': availability_zone,
    171             'source_volume': source_volume,
    172             'scheduler_hints': scheduler_hints,
    173             'key_manager': self.key_manager,
    174             'backup_source_volume': backup_source_volume,
    175         }
    176 
    177         try:
    178             flow_engine = create_volume.get_flow(self.scheduler_rpcapi,
    179                                                  self.volume_rpcapi,
    180                                                  self.db,
    181                                                  self.image_service,
    182                                                  check_volume_az_zone,
    183                                                  create_what)
    184         except Exception:
    185             LOG.exception(_("Failed to create api volume flow"))
    186             raise exception.CinderException(
    187                 _("Failed to create api volume flow"))
    188 
    189         flow_engine.run()
    190         volume = flow_engine.storage.fetch('volume')
    191         return volume

#### 4) calls cinder/volume/flows/api/create_volume.py
  * line 685: get_flow() does the following 
    * 1. Inject keys & values for dependent tasks.
    * 2. Extracts and validates the input keys & values. => line 704: ExtractVolumeRequestTask()
    * 3. Reserves the quota (reverts quota on any failures). => line 710: QuotaReserverTask()
    * 4. Creates the database entry. => line 711: EntryCreateTask()
    * 5. Commits the quota. => line 712: QuotaCommitTask()
    * 6. Casts to volume manager or scheduler for further processing. => line 716: VolumeCastTask() (5)

code: 

    685 def get_flow(scheduler_rpcapi, volume_rpcapi, db,
    686              image_service,
    687              az_check_functor,
    688              create_what):
    689     """Constructs and returns the api entrypoint flow.
    700 
    701     flow_name = ACTION.replace(":", "_") + "_api"
    702     api_flow = linear_flow.Flow(flow_name)
    703 
    704     api_flow.add(ExtractVolumeRequestTask(
    705         image_service,
    706         az_check_functor,
    707         rebind={'size': 'raw_size',
    708                 'availability_zone': 'raw_availability_zone',
    709                 'volume_type': 'raw_volume_type'}))

        44 class ExtractVolumeRequestTask(flow_utils.CinderTask):
        45     """Processes an api request values into a validated set of values.
        46 
        47     This tasks responsibility is to take in a set of inputs that will form
        48     a potential volume request and validates those values against a set of
        49     conditions and/or translates those values into a valid set and then returns
        50     the validated/translated values for use by other tasks.
        51 
        52     Reversion strategy: N/A
        53     """

    710     api_flow.add(QuotaReserveTask(),

        466 class QuotaReserveTask(flow_utils.CinderTask): 
        467     """Reserves a single volume with the given size & the given volume type.
        468 
        469     Reversion strategy: rollback the quota reservation.
        470 
        471     Warning Warning: if the process that is running this reserve and commit
        472     process fails (or is killed before the quota is rolled back or committed
        473     it does appear like the quota will never be rolled back). This makes
        474     software upgrades hard (inflight operations will need to be stopped or
        475     allowed to complete before the upgrade can occur). *In the future* when
        476     taskflow has persistence built-in this should be easier to correct via
        477     an automated or manual process.
        478     """

    711                  EntryCreateTask(db),

        388 class EntryCreateTask(flow_utils.CinderTask):
        389     """Creates an entry for the given volume creation in the database.
        390 
        391     Reversion strategy: remove the volume_id created from the database.
        392     """

    712                  QuotaCommitTask())

        550 class QuotaCommitTask(flow_utils.CinderTask):
        551     """Commits the reservation.
        555 
        556     Warning Warning: if the process that is running this reserve and commit
        557     process fails (or is killed before the quota is rolled back or committed
        558     it does appear like the quota will never be rolled back). This makes
        559     software upgrades hard (inflight operations will need to be stopped or
        560     allowed to complete before the upgrade can occur). *In the future* when
        561     taskflow has persistence built-in this should be easier to correct via
        562     an automated or manual process.
        563     """

    713 
    714     # This will cast it out to either the scheduler or volume manager via
    715     # the rpc apis provided.
    716     api_flow.add(VolumeCastTask(scheduler_rpcapi, volume_rpcapi, db))

        594 class VolumeCastTask(flow_utils.CinderTask):
        595     """Performs a volume create cast to the scheduler or to the volume manager.
        596
        597     This which will signal a transition of the api workflow to another child
        598     and/or related workflow on another component.
        599 
        600     Reversion strategy: N/A
        601     """

    717 
    718     # Now load (but do not run) the flow using the provided initial data.
    719     return taskflow.engines.load(api_flow, store=create_what)

#### 5) in cinder/volume/flows/api/create_volume.py
  * calls class VolumeCastTask function _cast_create_volume
    * line 637: `scheduler_rpcapi.create_volume` (5.1)
    * line 651: `volume_rpcapi.create_volume` (5.2)
  
code:

    613     def _cast_create_volume(self, context, request_spec, filter_properties):
    614         source_volid = request_spec['source_volid']
    615         volume_id = request_spec['volume_id']
    616         snapshot_id = request_spec['snapshot_id']
    617         image_id = request_spec['image_id']
    618         host = None
    619 
    620         if snapshot_id and CONF.snapshot_same_host:
    621             # NOTE(Rongze Zhu): A simple solution for bug 1008866.
    622             #
    623             # If snapshot_id is set, make the call create volume directly to
    624             # the volume host where the snapshot resides instead of passing     it
    625             # through the scheduler. So snapshot can be copy to new volume.
    626             snapshot_ref = self.db.snapshot_get(context, snapshot_id)
    627             source_volume_ref = self.db.volume_get(context,
    628                                                    snapshot_ref['volume_id']    )
    629             host = source_volume_ref['host']
    630         elif source_volid:
    631             source_volume_ref = self.db.volume_get(context, source_volid)
    632             host = source_volume_ref['host']
    633 
    634         if not host:
    635             # Cast to the scheduler and let it handle whatever is needed
    636             # to select the target host for this volume.
    637             self.scheduler_rpcapi.create_volume(
    638                 context,
    639                 CONF.volume_topic,
    640                 volume_id,
    641                 snapshot_id=snapshot_id,
    642                 image_id=image_id,
    643                 request_spec=request_spec,
    644                 filter_properties=filter_properties)
    645         else:
    646             # Bypass the scheduler and send the request directly to the volu    me
    647             # manager.
    648             now = timeutils.utcnow()
    649             values = {'host': host, 'scheduled_at': now}
    650             volume_ref = self.db.volume_update(context, volume_id, values)
    651             self.volume_rpcapi.create_volume(
    652                 context,
    653                 volume_ref,
    654                 volume_ref['host'],
    655                 request_spec,
    656                 filter_properties,
    657                 allow_reschedule=False,
    658                 snapshot_id=snapshot_id,
    659                 image_id=image_id,
    660                 source_volid=source_volid)

##### 5.1) calls cinder/sceduler/rpcapi.py 
  * scheduller_rpcapi = cinder.scheduler.rpcapi.
    * do a cast on operation cinder-scheduler 
      * message sent to scheduler manager, method volume_create() (5.1.1)

code:

    51     def create_volume(self, ctxt, topic, volume_id, snapshot_id=None,
    52                       image_id=None, request_spec=None,
    53                       filter_properties=None):
    54 
    55         cctxt = self.client.prepare(version='1.2')
    56         request_spec_p = jsonutils.to_primitive(request_spec)
    57         return cctxt.cast(ctxt, 'create_volume',
    58                           topic=topic,
    59                           volume_id=volume_id,
    60                           snapshot_id=snapshot_id,
    61                           image_id=image_id,
    62                           request_spec=request_spec_p,
    63                           filter_properties=filter_properties)

###### 5.1.1) calls cinder/scheduler/manager.py
  * line 88: calls create_volume method
    * line 93: create_volume.get_flow
      * create_volume = cinder.scheduler.flows.create_volume (5.1.2)
      * 1. Inject keys & values for dependent tasks.
      * 2. Extracts a scheduler specification from the provided inputs.
      * 3. Attaches 2 activated only on *failure* tasks (one to update the db status and one to notify on the MQ of the failure that occurred).
      * 4. Uses provided driver to to then select and continue processing of volume request.
    * line 94: self.driver 
      * which is scheduler_driver, which is cinder.scheduler.filter_scheduler by default

code:

    88     def create_volume(self, context, topic, volume_id, snapshot_id=None,
    89                       image_id=None, request_spec=None,
    90                       filter_properties=None):
    91 
    92         try:
    93             flow_engine = create_volume.get_flow(context,
    94                                                  db, self.driver,
    95                                                  request_spec,
    96                                                  filter_properties,
    97                                                  volume_id,
    98                                                  snapshot_id,
    99                                                  image_id)

##### 5.1.2) calls cinder/scheduler/flows/create_volume.py 
  * line 138: `driver.schedule_create_volume()`
    * where driver = self.driver from 5.1.1 which is filter_scheduler driver
      * calls method `schedule_create_volume()`
        * calls volume_rpcapi in cinder.volume.rpcapi (cinder/5.2)

the code for filter scheduler in **cinder/scheduler/filter_scheduler.py**

    63     def schedule_create_volume(self, context, request_spec, filter_properties):
    64         weighed_host = self._schedule(context, request_spec,
    65                                       filter_properties)
    66 
    67         if not weighed_host:
    68             raise exception.NoValidHost(reason="")
    69 
    70         host = weighed_host.obj.host
    71         volume_id = request_spec['volume_id']
    72         snapshot_id = request_spec['snapshot_id']
    73         image_id = request_spec['image_id']
    74 
    75         updated_volume = driver.volume_update_db(context, volume_id, host)
    76         self._post_select_populate_filter_properties(filter_properties,
    77                                                      weighed_host.obj)
    78 
    79         # context is not serializable
    80         filter_properties.pop('context', None)
    81 
    82         self.volume_rpcapi.create_volume(context, updated_volume, host,
    83                                          request_spec, filter_properties,
    84                                          allow_reschedule=True,
    85                                          snapshot_id=snapshot_id,
    86                                          image_id=image_id)

##### 5.2) calls cinder/volume/rpcapi.py
  * `volume_rpcapi` = `cinder.volume.rpcapi`, calls method `create_volume`
    * which does cast operation and sends the message to volume **manager** line 72

code: 

    64     def create_volume(self, ctxt, volume, host,
    65                       request_spec, filter_properties,
    66                       allow_reschedule=True,
    67                       snapshot_id=None, image_id=None,
    68                       source_volid=None):
    69 
    70         cctxt = self.client.prepare(server=host, version='1.4')
    71         request_spec_p = jsonutils.to_primitive(request_spec)
    72         cctxt.cast(ctxt, 'create_volume',
    73                    volume_id=volume['id'],
    74                    request_spec=request_spec_p,
    75                    filter_properties=filter_properties,
    76                    allow_reschedule=allow_reschedule,
    77                    snapshot_id=snapshot_id,
    78                    image_id=image_id,
    79                    source_volid=source_volid),

##### 5.3) calls cinder/volume/manager.py 
  * line 310: calls method `create_volume()`
    * line 3232: calls `create_volume.get_flow()`
    * `create_volume` = `cinder.volume.flows.manager.create_volume`
    * volume flow **manager** will constract and returns the manager endpoint flow (5.4)
      * line 326 `self.driver` is defined in class `VolumeManager` line 204 
      * `self.driver = importutilis.import_object(volume_driver, configuration=self.configuration, db=self.db, host=self.host)`

code: 

    310     def create_volume(self, context, volume_id, request_spec=None,
    311                       filter_properties=None, allow_reschedule=True,
    312                       snapshot_id=None, image_id=None, source_volid=None):
    313 
    314         """Creates the volume."""
    315         context_saved = context.deepcopy()
    316         context = context.elevated()
    317         if filter_properties is None:
    318             filter_properties = {}
    319 
    320         try:
    321             # NOTE(flaper87): Driver initialization is
    322             # verified by the task itself.
    323             flow_engine = create_volume.get_flow(
    324                 context,
    325                 self.db,
    326                 self.driver,
    327                 self.scheduler_rpcapi,
    328                 self.host,
    329                 volume_id,
    330                 snapshot_id=snapshot_id,
    331                 image_id=image_id,
    332                 source_volid=source_volid,
    333                 allow_reschedule=allow_reschedule,
    334                 reschedule_context=context_saved,
    335                 request_spec=request_spec,
    336                 filter_properties=filter_properties)
    337         except Exception:
    338             LOG.exception(_("Failed to create manager volume flow"))
    339             raise exception.CinderException(
    340                 _("Failed to create manager volume flow"))
    341 
    342         if snapshot_id is not None:
    343             # Make sure the snapshot is not deleted until we are done with      it.
    344             locked_action = "%s-%s" % (snapshot_id, 'delete_snapshot')
    345         elif source_volid is not None:
    346             # Make sure the volume is not deleted until we are done with it     .
    347             locked_action = "%s-%s" % (source_volid, 'delete_volume')
    348         else:
    349             locked_action = None
    350 
    351         def _run_flow():
    352             # This code executes create volume flow. If something goes wron     g,
    353             # flow reverts all job that was done and reraises an exception.
    354             # Otherwise, all data that was generated by flow becomes availa     ble
    355             # in flow engine's storage.
    356             flow_engine.run()

##### 5.4) calls cinder/volume/flows/manager/create_volume.py
  * 1. Determines if rescheduling is enabled (ahead of time).
  * 2. Inject keys & values for dependent tasks.
  * 3. Selects 1 of 2 activated only on *failure* tasks (one to update the db status & notify or one to update the db status & notify & *reschedule*). (line 694)
  * 4. Extracts a volume specification from the provided inputs. (line 700)
  * 5. Notifies that the volume has start to be created. (line 701)
  * 6. Creates a volume from the extracted volume specification. (line 702)
  * 7. Attaches a on-success *only* task that notifies that the volume creation has ended and performs further database status updates. (line 703)

code: 

    659 def get_flow(context, db, driver, scheduler_rpcapi, host, volume_id,
    660              allow_reschedule, reschedule_context, request_spec,
    661              filter_properties, snapshot_id=None, image_id=None,
    662              source_volid=None):

Blah comments 

    678     flow_name = ACTION.replace(":", "_") + "_manager"
    679     volume_flow = linear_flow.Flow(flow_name)
    680 
    681     # This injects the initial starting flow values into the workflow so tha    t
    682     # the dependency order of the tasks provides/requires can be correctly
    683     # determined.
    684     create_what = {
    685         'context': context,
    686         'filter_properties': filter_properties,
    687         'image_id': image_id,
    688         'request_spec': request_spec,
    689         'snapshot_id': snapshot_id,
    690         'source_volid': source_volid,
    691         'volume_id': volume_id,
    692     }
    693 
    694     volume_flow.add(ExtractVolumeRefTask(db, host))
    695 
    696     if allow_reschedule and request_spec:
    697         volume_flow.add(OnFailureRescheduleTask(reschedule_context,
    698                                                 db, scheduler_rpcapi))
    699 
    700     volume_flow.add(ExtractVolumeSpecTask(db),
    701                     NotifyVolumeActionTask(db, "create.start"),
    702                     CreateVolumeFromSpecTask(db, driver),
    703                     CreateVolumeOnFinishTask(db, "create.end"))
    704 
    705     # Now load (but do not run) the flow using the provided initial data.
    706     return taskflow.engines.load(volume_flow, store=create_what)

##### 5.5) in cinder/volume/flows/manager/create_volume.py 
  * line 314 `class CreateVolumeFromSpecTask` has different method that correspond to differentprovided specs. And those method will call the corrseponding method in `self.driver` specified in volume/manager.py 
  * for example `_create_from_image()`
    * line 534: clone the image to volume 
    * line 536: if not clone
        * line 545: `driver.create_volume()` to create volume
        * line 548: call `db.volume_update()` to update the volume and get `volume_ref`
        * line 558: copy image to volume
  * the driver does all the work and done.......FINALLY 
    * driver implementation in cinder/volume/driver/*

code:

    522     def _create_from_image(self, context, volume_ref,
    523                            image_location, image_id, image_meta,
    524                            image_service, **kwargs):

Blah debug message logging and comments

    534         model_update, cloned = self.driver.clone_image(
    535             volume_ref, image_location, image_id, image_meta)

Blah todo comments

    536         if not cloned:    
    544             # Create the volume and then download the image onto the volume.
    545             model_update = self.driver.create_volume(volume_ref)
    546             updates = dict(model_update or dict(), status='downloading')
    547             try:
    548                 volume_ref = self.db.volume_update(context,
    549                                                    volume_ref['id'], updates)
    550             except exception.CinderException:
    551                 LOG.exception(_("Failed updating volume %(volume_id)s with "
    552                                 "%(updates)s") %
    553                               {'volume_id': volume_ref['id'],
    554                                'updates': updates})
    555             self._copy_image_to_volume(context, volume_ref,
    556                                        image_id, image_location, image_service)
    557 
    558         self._handle_bootable_volume_glance_meta(context, volume_ref['id'],
    559                                                  image_id=image_id,
    560                                                  image_meta=image_meta)
    561         return model_update

