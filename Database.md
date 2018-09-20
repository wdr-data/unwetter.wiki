# Database
We use MongoDB as database. On this wiki site, you'll find information about the used data models.

## Data model for alert events
We store all alerts and alert-updates as events from the DWD-API in `collection.unwetter.events`.

Example `event`:
```
{
'areas': [{'name': 'Kreis Starnberg', 'warn_cell_id': '109188000'},
           {'name': 'Stadt Kempten (Allgäu)', 'warn_cell_id': '109763000'},
           {'name': 'Kreis Landsberg am Lech', 'warn_cell_id': '109181000'},
           {'name': 'Stadt Kaufbeuren', 'warn_cell_id': '109762000'}],
 'certainty': 'Likely',
 'description': 'Es tritt Dauerregen auf. Dabei werden Niederschlagsmengen '
                'zwischen 40 l/m² und 60 l/m² erwartet.',
 'effective': datetime.datetime(2018, 8, 31, 8, 56, tzinfo=datetime.timezone(datetime.timedelta(seconds=7200), '+02:00')),
 'event': 'DAUERREGEN',
 'expires': datetime.datetime(2018, 9, 2, 0, 0, tzinfo=datetime.timezone(datetime.timedelta(seconds=7200), '+02:00')),
 'headline': 'Amtliche WARNUNG vor DAUERREGEN',
 'id': '2.49.0.1.276.0.DWD.PVW.1535698560000.e9a39425-f400-43e3-b9fd-fd58806e9568.DEU',
 'instruction': None,
 'msg_type': 'Update',
 'onset': datetime.datetime(2018, 8, 31, 8, 56, tzinfo=datetime.timezone(datetime.timedelta(seconds=7200), '+02:00')),
 'response_type': 'None',
 'sender': 'CAP@dwd.de',
 'sent': datetime.datetime(2018, 8, 31, 8, 56, tzinfo=datetime.timezone(datetime.timedelta(seconds=7200), '+02:00')),
 'severity': 'Moderate',
 'states': ['BY'],
 'status': 'Actual',
 'urgency': 'Immediate'
 'parameter': {
     'Böen': '<65 [km/h]',
     'Hagel': '2 [cm],
   },
 'regions':[
    ['Köln-Bonn', 0.8],
    ['Süden', 0.3],
  ],
 'references':[
     2.49.0.1.276.0.DWD.PVW.1509213460000.e9a39425-f400-43e3-b9fd-fd23906f2388.DEU,
     2.49.0.1.276.0.DWD.PVW.1532398023700.e9a39425-f400-43e3-b9fd-fd58806e0938.DEU,
  ],
}

```
Detailed information about [`regions`](https://github.com/wdr-data/unwetter/wiki/RegionAlgorithm)