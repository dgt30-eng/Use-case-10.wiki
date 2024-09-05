**Use case 10** is dedicated to information related to sporting events

DGT 3.0 Plataform , with the perimeter beaconing service for sporting events, collects and publishes information on the real-time location of all sporting events (cycling competitions, road athletics events, rallies, etc.) that affect circulation and safety road of the users who transit through the roads of the Spanish territory.

V-2 beacons, to track events, and connected cones, that will report the various road closures in the vicinity of the circuit to ensure safety, will be used. In this way, the user better plans their trips, and consider the option of using public transport that allows the reduction of polluting emissions.

The beaconing information of sporting events that reaches the end user will depend on the implementation carried out by the agent/third party that consumes the information from the DGT 3.0 platform and publishes it through the vehicle information system, mobile application or other devices.

The platform has two different functionalities for the **publication (sending)** and for the **subscription (reception)** of information. The first is through a REST API and the second through a real-time MQTT service.

Both the publication and subscription functionality require different access certificates that must be requested and supplied by DGT 3.0. These certificates, if they have not already been requested, must be requested from *[soporte@cmobility30.es](mailto:soporte@cmobility30.es)*.


Below are the URLs with which each functionality is accessed:

| Mode        | URL                                    | Description                                                                                                                           |
| ----------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Publication | https://pre.cmobility30.es/use-case-10 | Client integration environment endpoint for publishing (certain publishing methods will be accessible for consumption) |
| Suscription | ssl://preproduction.cmobility30.es:8883  | Integration environment endpoint for subscription  trough MQTT                                                                             |

The two functionalities are described below.

## Publication

This use case has a REST API for the publication (sending) of the data by the companies that so wish. Details of this can be found in the following sections:

- General details for making a request:

> [General · (cmobility30.es)](https://github.com/dgt30-eng/General/wiki)

- Information regarding the specific methods of the use case:

> [Publication methods](https://github.com/dgt30-eng/Use-case-10/wiki/Metodos)

- Information regarding the details of the master tables:

> [Master Tables](https://github.com/dgt30-eng/Use-case-10/wiki/Tablas-Maestras)

## Suscription

This use case also has a subscription (receiving) data service for companies that wish to do so via the MQTT protocol. This use case is only for receiving the tracking of cones and v2 beacons.

Details of the MQTT subscription for this use case 10 (Sport events) can be found below:

MQTT (MQ Telemetry Transport) is a messaging protocol that is used as a simple and lightweight method to transfer data to/from low power devices.

The protocol supports a single messaging pattern, each message is published in a topic to which you must subscribe to receive the information. There are two different topics, to represent cone information and v2 signals.

Subscription to the service in this use case must be via the topics:

> out_usecase10_cones

> out_usecase10_v2


The events are published in the topic in JSON format. Here you can see an example for each topic:

out_usecase10_cones:

```json
{
"actionId":"f58ed72f41c9f3e10dd34e62afb7bf2a92b313e1bb2f74e367de80092c854a7c",
"timestamp":"2024-09-03T10:02:01.203Z",
"lon":-3.68563,
"lat":40.24298,
"eventTypeId":2
}
```

out_usecase10_v2:

```json
{
"actionId":"bb0bf84312ed13e30591279a6e0bc8e3ea46901161703dd2f045868e0bc71904",
"beaconTypeId":1,
"lon":-7.009654361999935,
"lat":38.52736428400004,
"timestamp":"2024-09-03T10:25:26.932Z",
"speed":50.0
}
```

Description of the fields for the use case of "Eventos deportivos" through the DGT 3.0 platform.

- **actionId** (Text): Unique identifier of an event.
- **beaconTypeId** (Integer number): Beacon type.
- **lon** (Decimal number): longitude of WGS 84 type coordinates where the event has been generated.
- **lat** (Decimal number): latitude of WGS 84 type coordinates where the event has been generated.
- **timestamp** (UTC Date): Date and time in UTC format of the moment in which the event was generated. It needs to be a maximum of 30 seconds old with respect to UTC time.
- **speed** (Decimal number): Speed at which a v2 device moves.

More information and an example connection can be found [here](https://github.com/dgt30-eng/General/wiki/MQTT).

## Errors

As stated above, all HTTP responses other than **200 – OK** can be considered **invalid**. Nevertheless, certain API methods can reply with code **202 - ACCEPTED** along with a description indicating  the reason for acceptance. Regardless of whether the message code is 202 or an error code, the format of the error response is like the following example:

```json
{
    "status": 401,
    "code": 1,
    "message": "User not found or valid"
}
```

#### Partially satisfactory responses

- HTTP Status: **202 - Accepted**

  | Code | Message                                                          |
  | ---- | ---------------------------------------------------------------- |
  | 27   | One more Beacon is expected in order to do the dynamic tracking  |



Information regarding errors in this use case can be found here. These errors will have three main categories:

#### Authentication Error

- HTTP Status: **401 - Unauthorized**
  
  | Code | Message                 |
  | ---- | ----------------------- |
  | 1    | User not found or valid |

#### Client Error

- HTTP Status: **400 - Bad Request**
  
  | Code | Message                                                             |
  | ---- | ------------------------------------------------------------------- |
  | 0    | Authenticate                                                        |
  | 2    | Entity ID not found                                                 |
  | 3    | Missing required property                                           |
  | 4    | The entity received cannot be proccessed                            |
  | 5    | Incorrect token received                                            |
  | 6    | Expired token received                                              |
  | 7    | There is an error with the token provided. Please request a new one |
  | 8    | No token received                                                   |
  | 9    | Required request body is missing                                    |
  | 10   | Event is marked as expired by timestamp                             |
  | 11   | Missing request header                                              |
  | 12   | Access denied role                                                  |
  | 13   | Unique key violated                                                 |
  | 14   | There is an error in one or more elements                           |
  | 15   | Invalid GeoJson                                                     |
  | 16   | GeoJson does not belong to municipality                             |
  | 17   | TimestampStart should be future                                     |
  | 18   | TimestampEnd should be future                                       |
  | 19   | TimestampStart should be before TimestampEnd                        |
  | 20   | The type is not a cone                                              |
  | 21   | Cone use type has to be Infrastructure                              |
  | 22   | Cone vehicle type has to be None                                    |
  | 23   | The beacon type must have value 4 (Unique)                          |
  | 24   | The plan requested to track was not found                           |
  | 25   | The event requested to track has not started yet or has already finished  |
  | 26   | The provided coordinates for both dynamic tracking beacons are exactly the same |

In the case of obtaining an *error 3 - Missing required property*, the response obtained will have a value in the *message* that will indicate the fields that are missing to be sent:

```json
{
    "status": 400,
    "code": 3,
    "message": "[cityIne: must not be null, parkingId: must not be null, timestamp: must not be null]"
}
```

#### Server error

- HTTP Status: **500 - Internal Server Error**
  
  | Code | Message        |
  | ---- | -------------- |
  | 15   | Internal error |
