# Access

Access is provided via a token set against a particular user account.

Please contact us if you would like to be provided with an access token.

The base address of all endpoints is currently: `https://restarters.net/api/`.

The API token can be appended as a query string parameter named `api_token`, or as part of the request payload, or as a `Bearer` token in the `Authorization` header of the request.

# Available calls

All requests are GET requests, with no additional headers required.

All responses are JSON formatted.

## Network

### Groups for a given group tag

#### Endpoint

    /groups/network

Individual user accounts are given access to a specific group tag.

If you are a repair network, get in touch to find out what the id of your group tag is.

#### Payload

A list of groups that have been tagged with the corresponding group tag is returned.

``` json
{
    "groups": [
        {
          "id": 1,
          "name": "Restart HQ",
          "location": {
            "value": "London, UK",
            "country": "United Kingdom",
            "latitude": "51.5073509",
            "longitude": "-0.1277583"
          },
          "website": "https://www.meetup.com/Restarters-London",
          "description": "<p>We run events in greater Camden and Brixton, and help coordinate with other groups running Restart Parties across London.&nbsp;</p><p>In autumn of 2016 and 2017, we went on&nbsp;<a href=\"https://therestartproject.org/groups/london-tour-2016/\" target=\"_blank\">a special tour across London</a>.</p><p>We also help groups get started across England, the UK and the world.</p>",
          "image_url": "https://restarters.net/uploads/mid_1443859088d435993655e206e6dcb7d69e7ac1d939e80d927e11115.png",
          "upcoming_parties": [],
          "past_parties": [
            {
              "event_id": 982,
              "event_date": "2019-04-04",
              "start_time": "18:30:00",
              "end_time": "21:30:00",
              "name": "Belsize Community Library",
              "location": {
                "value": "1 Antrim Grove, Belsize Park, London NW3 4XP",
                "latitude": 51.5483,
                "longitude": -0.162075
              }
            }
          ],
          "impact": {
            "volunteers": 2429,
            "hours_volunteered": 3033,
            "parties_thrown": 108,
            "waste_prevented": 2069.735000000001,
            "co2_emissions_prevented": 40177.6908033415
          },
          "widgets": {
            "headline_stats": "https://restarters.net/group/stats/1",
            "co2_equivalence_visualisation": "https://restarters.net/outbound/info/group/1/manufacture"
          }
        }
    ]
}
```

### Events for a given group tag

#### Endpoint

    /events/network

Individual user accounts are given access to a specific group tag.

There should be one group tag per repair network.

#### Payload

A list of events that belong to groups with the given group tag is returned.

``` json
{
    "events": [
        {
            "id": 1,
            "group": {
                "id": 1,
                "name": "Restart HQ",
                "description": "Come join us at our March repair event, there will be pizza for all!",
                "image_url": "https://restarters.net/restart-hq.jpg",
                "volunteers": 15,
                "participants": 948,
                "hours_volunteered": 1218,
                "parties_thrown": 35,
                "waste_prevented": 1177,
                "co2_emissions_prevented": 17238
            },
            "event_date": "2019-03-13",
            "start_time": "14:00:00",
            "end_time": "16:00:00",
            "name": "Restart at The Old Chapel",
            "location": {
                "value": "33 Church Street, Coggeshall, Essex, CO6 1TX",
                "latitude": "51.87221",
                "longitude": "0.68815"
            },
            "description": "Come join us at our March repair event, there will be pizza for all!",
            "user": {
                "id": 1,
                "name": "Dean Appleton-Claydon"
            },
            "impact": {
                "participants": 35,
                "volunteers": 12,
                "waste_prevented": 65,
                "co2_emissions_prevented": 512,
                "devices_fixed": 18,
                "devices_repairable": 15,
                "devices_dead": 2
            },
            "widgets": {
                "headline_stats": "https://restarters.net/party/stats/616/wide",
                "co2_equivalence_visualisation": "https://restarters.net/outbound/info/party/616/manufacture"
            },
            "hours_volunteered": 20.3
        }
    ]
}
```


### Filtering by date range

The group and event endpoints for a group tag can be filtered by a date range from which to bring back events.

Dates are provided in YYYY-MM-DD format.

e.g.

```
/events/network/2018-04-03/2019-08-04
```

## Individual groups

### Endpoint

    /group/{group_id}
    
#### Payload

``` json
  {
    "id": 1,
    "name": "Restart HQ",
    "location": {
      "value": "London, UK",
      "country": "United Kingdom",
      "latitude": "51.5073509",
      "longitude": "-0.1277583"
    },
    "website": "https://www.meetup.com/Restarters-London",
    "description": "<p>We run events in greater Camden and Brixton, and help coordinate with other groups running Restart Parties across London.&nbsp;</p><p>In autumn of 2016 and 2017, we went on&nbsp;<a href=\"https://therestartproject.org/groups/london-tour-2016/\" target=\"_blank\">a special tour across London</a>.</p><p>We also help groups get started across England, the UK and the world.</p>",
    "image_url": "https://restarters.net/uploads/mid_1443859088d435993655e206e6dcb7d69e7ac1d939e80d927e11115.png",
    "upcoming_parties": [],
    "past_parties": [
      {
        "event_id": 982,
        "event_date": "2019-04-04",
        "start_time": "18:30:00",
        "end_time": "21:30:00",
        "name": "Belsize Community Library",
        "location": {
          "value": "1 Antrim Grove, Belsize Park, London NW3 4XP",
          "latitude": 51.5483,
          "longitude": -0.162075
        }
      }
    ],
    "impact": {
      "volunteers": 2429,
      "hours_volunteered": 3033,
      "parties_thrown": 108,
      "waste_prevented": 2069.735000000001,
      "co2_emissions_prevented": 40177.6908033415
    },
    "widgets": {
      "headline_stats": "https://restarters.net/group/stats/1",
      "co2_equivalence_visualisation": "https://restarters.net/outbound/info/group/1/manufacture"
    }
  }
```

## Individual events

### Endpoint

    /event/{event_id}

### Payload

``` json
{
  "id": 982,
  "group": {
    "id": 1,
    "name": "Restart HQ",
    "description": "<p>We run events in greater Camden and Brixton, and help coordinate with other groups running Restart Parties across London.&nbsp;</p><p>In autumn of 2016 and 2017, we went on&nbsp;<a href=\"https://therestartproject.org/groups/london-tour-2016/\" target=\"_blank\">a special tour across London</a>.</p><p>We also help groups get started across England, the UK and the world.</p>",
    "image_url": "https://restarters.net/uploads/mid_1443859088d435993655e206e6dcb7d69e7ac1d939e80d927e11115.png",
    "volunteers": 2429,
    "participants": 48,
    "hours_volunteered": 3033,
    "parties_thrown": 108,
    "waste_prevented": 2069.735000000001,
    "co2_emissions_prevented": 40177.6908033415
  },
  "event_date": "2019-04-04",
  "start_time": "18:30:00",
  "end_time": "21:30:00",
  "name": "Belsize Community Library",
  "location": {
    "value": "1 Antrim Grove, Belsize Park, London NW3 4XP",
    "latitude": 51.5483,
    "longitude": -0.162075
  },
  "description": "<p>This lovely library is a great place to come and fix, see you soon!<br></p>",
  "user": [],
  "impact": {
    "participants": 10,
    "volunteers": 9,
    "waste_prevented": 14.979999999999999,
    "co2_emissions_prevented": 360.69,
    "devices_fixed": 5,
    "devices_repairable": 6,
    "devices_dead": 1
  },
  "widgets": {
    "headline_stats": "https://restarters.net/party/stats/982/wide",
    "co2_equivalence_visualisation": "https://restarters.net/outbound/info/party/982/manufacture"
  },
  "hours_volunteered": 39
}
```

