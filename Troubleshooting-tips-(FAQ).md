### Trips on the phone stay in _draft_ (green background) forever ###

Trips are converted from draft -> processed when the intake pipeline has been run successfully on them.
- Instructions for running the intake pipeline for a single user (in debug mode): https://github.com/e-mission/e-mission-server#quick-start
- Instructions for running the intake pipeline as part of a cronjob: https://github.com/e-mission/e-mission-server/wiki/Deploying-your-own-server-to-production#the-analysis-pipeline

#### Check 1: Was there an error while running the pipeline? ####

The pipeline run logs are in the location configured in https://github.com/e-mission/e-mission-server/wiki/Deploying-your-own-server-to-production#configuring-logs (`/var/tmp`) by default. The logs are automatically compressed and should be viewed using `zless`/`bzless` or `zcat`/`bzcat`.

If all went well, you should see logs like the ones below, which indicate that user with UUID = 'f973520d-a339-44c8-bc02-6e35430a7b63' has trips for days `2017-09-03`, `2017-09-09` and `2017-09-10`.

```
2017-10-03 23:55:37,908:DEBUG:140303737620224:Found 0 messages in response to query {'$o
r': [{'metadata.key': 'manual/incident'}], 'user_id': UUID('f973520d-a339-44c8-bc02-6e35
430a7b63'), 'data.ts': {'$lte': 1505016612.259, '$gte': 1505016082.7513525}}
....
2017-10-03 23:55:37,909:DEBUG:140303737620224:After binning, we have 3 bins, of which 0
are empty
2017-10-03 23:55:37,910:DEBUG:140303737620224:Adding 2 trips for day 2017-09-09
2017-10-03 23:55:37,928:DEBUG:140303737620224:Result = {'updatedExisting': True, u'nModified': 1, u'ok': 1.0, u'n': 1} after updating document diary/trips-2017-09-09
2017-10-03 23:55:37,928:DEBUG:140303737620224:Adding 7 trips for day 2017-09-10
2017-10-03 23:55:37,996:DEBUG:140303737620224:Result = {'updatedExisting': True, u'nModified': 1, u'ok': 1.0, u'n': 1} after updating document diary/trips-2017-09-10
2017-10-03 23:55:37,996:DEBUG:140303737620224:Adding 9 trips for day 2017-09-03
2017-10-03 23:55:38,087:DEBUG:140303737620224:Result = {'updatedExisting': True, u'nModified': 1, u'ok': 1.0, u'n': 1} after updating document diary/trips-2017-09-03
2017-10-03 23:55:38,088:DEBUG:140303737620224:curr_key_list = [u'common-trips', u'diary/trips-2017-09-09', u'diary/trips-2017-09-10', u'diary/trips-2017-09-03'], valid_key_list = [u'diary/trips-2017-09-09', u'diary/trips-2017-09-10', u'diary/trips-2017-09-03', 'config/sensor_config', 'config/sync_config', 'config/consent']
2017-10-03 23:55:38,095:DEBUG:140303737620224:obsolete keys are: set([u'common-trips'])
2017-10-03 23:55:38,096:DEBUG:140303737620224:Result of removing document with key common-trips is {u'ok': 1.0, u'n': 1}
```

If you don't see those messages for a particular user, you need to look back and find the error that occurred earlier in the pipeline. If you do see these messages, you should be able to the timeline for those days on the phone. 

#### Check 2: Is there any error in the webserver? ####

The webserver logs are in the same location as the intake pipeline logs. The webserver is multi-threaded, so the thread id is part of the log message - e.g.

```
Formatted time:         LEVEL:   threadid:    message
2017-09-17 04:59:48,096:DEBUG:140063347021568:Called timeline.getTrips/2017-09-16
```

They also have a `START` and `END` log bookending every call, and the `END` log message also shows the UUID - e.g.

```
2017-09-30 17:54:19,218:DEBUG:140063355414272:START POST /timeline/getTrips/2017-08-12
2017-09-30 17:54:19,269:DEBUG:140063355414272:END POST /timeline/getTrips/2017-08-12 f973520d-a339-44c8-bc02-6e35430a7b63 0.0516500473022
```

And to map the username to the UUID (if you are testing), or the UUID to the username (if you want to see who was affected by an error), you can use the UUID database - e.g.

```
$ ~/e-mission-server$ ./e-mission-ipy.bash
Python 2.7.13 |Anaconda custom (64-bit)| (default, Dec 20 2016, 23:09:15)
Type "copyright", "credits" or "license" for more information.

IPython 5.3.0 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
help      -> Python's own help system.
object?   -> Details about 'object', use 'object??' for extra details.

In [1]: import emission.core.get_database as edb

In [2]: from uuid import UUID

In [4]: edb.get_uuid_db().find_one({"uuid": UUID("f973520d-a339-44c8-bc02-6e35430a7b63")
   ...: })
Out[4]:
{u'_id': ObjectId('59a5965d22e316f169fc2b8f'),
 u'update_ts': datetime.datetime(2017, 9, 30, 8, 57, 52, 33000),
 u'user_email': u'<redacted>',
 u'uuid': UUID('f973520d-a339-44c8-bc02-6e35430a7b63')}

In [5]: edb.get_uuid_db().find_one({"user_email": "<redacted>"})
Out[5]:
{u'_id': ObjectId('59a5965d22e316f169fc2b8f'),
 u'update_ts': datetime.datetime(2017, 9, 30, 8, 57, 52, 33000),
 u'user_email': u'<redacted>',
 u'uuid': UUID('f973520d-a339-44c8-bc02-6e35430a7b63')}
```