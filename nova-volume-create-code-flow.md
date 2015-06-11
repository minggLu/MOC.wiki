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
    * create_volume from cinder.volume.flows.api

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

code: 

    685 def get_flow(scheduler_rpcapi, volume_rpcapi, db,
    686              image_service,
    687              az_check_functor,
    688              create_what):
    689     """Constructs and returns the api entrypoint flow.
    690 
    691     This flow will do the following:
    692 
    693     1. Inject keys & values for dependent tasks.
    694     2. Extracts and validates the input keys & values.
    695     3. Reserves the quota (reverts quota on any failures).
    696     4. Creates the database entry.
    697     5. Commits the quota.
    698     6. Casts to volume manager or scheduler for further processing.
    699     """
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


