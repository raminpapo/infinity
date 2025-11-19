# Keywords Index: mqtt.h

**Source:** `third_party/curl/lib/mqtt.h`
**Total Keywords:** 122

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_h_docs.md)

### `actual`

```

  MQTT_NOSTATE /* 7 - never used an actual state */
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `after`

```
  enum mqttstate state;
  enum mqttstate nextstate; /* switch to this after remaining length is
                               done */
```

[↑ Back to docs](mqtt_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)

### `arriving`

```
  struct dynbuf recvbuf;
  unsigned char pkt_hd[4]; /* for decoding the arriving packet length */
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_h_docs.md)

### `bjorn`

```
 *
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `byte`

```
  /* when receiving */
  size_t npacket; /* byte counter */
  unsigned char firstbyte;
```

[↑ Back to docs](mqtt_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)

### `CURL_DISABLE_MQTT`

```

#ifndef CURL_DISABLE_MQTT
extern const struct Curl_handler Curl_handler_mqtt;
```

[↑ Back to docs](mqtt_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `Curl_handler`

```
#ifndef CURL_DISABLE_MQTT
extern const struct Curl_handler Curl_handler_mqtt;
#endif
```

[↑ Back to docs](mqtt_h_docs.md)

### `Curl_handler_mqtt`

```
#ifndef CURL_DISABLE_MQTT
extern const struct Curl_handler Curl_handler_mqtt;
#endif
```

[↑ Back to docs](mqtt_h_docs.md)

### `char`

```
struct MQTT {
  char *sendleftovers;
  size_t nsend; /* size of sendleftovers */
```

[↑ Back to docs](mqtt_h_docs.md)

### `const`

```
#ifndef CURL_DISABLE_MQTT
extern const struct Curl_handler Curl_handler_mqtt;
#endif
```

[↑ Back to docs](mqtt_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `counter`

```
  /* when receiving */
  size_t npacket; /* byte counter */
  unsigned char firstbyte;
```

[↑ Back to docs](mqtt_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_h_docs.md)


## D

### `data`

```

/* protocol-specific transfer-related data */
struct MQTT {
```

[↑ Back to docs](mqtt_h_docs.md)

### `decoding`

```
  struct dynbuf recvbuf;
  unsigned char pkt_hd[4]; /* for decoding the arriving packet length */
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_MQTT_H
#define HEADER_CURL_MQTT_H
/***************************************************************************
```

[↑ Back to docs](mqtt_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `done`

```
  enum mqttstate nextstate; /* switch to this after remaining length is
                               done */
  unsigned int packetid;
```

[↑ Back to docs](mqtt_h_docs.md)

### `dynbuf`

```
  size_t remaining_length;
  struct dynbuf recvbuf;
  unsigned char pkt_hd[4]; /* for decoding the arriving packet length */
```

[↑ Back to docs](mqtt_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `endif`

```
extern const struct Curl_handler Curl_handler_mqtt;
#endif

```

[↑ Back to docs](mqtt_h_docs.md)

### `enum`

```

enum mqttstate {
  MQTT_FIRST,             /* 0 */
```

[↑ Back to docs](mqtt_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `extern`

```
#ifndef CURL_DISABLE_MQTT
extern const struct Curl_handler Curl_handler_mqtt;
#endif
```

[↑ Back to docs](mqtt_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)

### `firstbyte`

```
  size_t npacket; /* byte counter */
  unsigned char firstbyte;
  size_t remaining_length;
```

[↑ Back to docs](mqtt_h_docs.md)

### `for`

```
  MQTT_SUBACK_COMING,     /* 4 - the SUBACK remainder */
  MQTT_PUBWAIT,    /* 5 - wait for publish */
  MQTT_PUB_REMAIN,  /* 6 - wait for the remaind...
```

[↑ Back to docs](mqtt_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mqtt_h_docs.md)


## H

### `HEADER_CURL_MQTT_H`

```
#ifndef HEADER_CURL_MQTT_H
#define HEADER_CURL_MQTT_H
```

[↑ Back to docs](mqtt_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mqtt_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_MQTT_H
#define HEADER_CURL_MQTT_H
```

[↑ Back to docs](mqtt_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `int`

```
                               done */
  unsigned int packetid;
};
```

[↑ Back to docs](mqtt_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mqtt_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `length`

```
  enum mqttstate state;
  enum mqttstate nextstate; /* switch to this after remaining length is
                               done */
```

[↑ Back to docs](mqtt_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)


## M

### `MQTT`

```
#ifndef HEADER_CURL_MQTT_H
#define HEADER_CURL_MQTT_H
```

[↑ Back to docs](mqtt_h_docs.md)

### `MQTT_CONNACK`

```
  MQTT_REMAINING_LENGTH,  /* 1 */
  MQTT_CONNACK,           /* 2 */
  MQTT_SUBACK,            /* 3 */
```

[↑ Back to docs](mqtt_h_docs.md)

### `MQTT_FIRST`

```
enum mqttstate {
  MQTT_FIRST,             /* 0 */
  MQTT_REMAINING_LENGTH,  /* 1 */
```

[↑ Back to docs](mqtt_h_docs.md)

### `MQTT_NOSTATE`

```

  MQTT_NOSTATE /* 7 - never used an actual state */
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `MQTT_PUBWAIT`

```
  MQTT_SUBACK_COMING,     /* 4 - the SUBACK remainder */
  MQTT_PUBWAIT,    /* 5 - wait for publish */
  MQTT_PUB_REMAIN,  /* 6 - wait for the remaind...
```

[↑ Back to docs](mqtt_h_docs.md)

### `MQTT_PUB_REMAIN`

```
  MQTT_PUBWAIT,    /* 5 - wait for publish */
  MQTT_PUB_REMAIN,  /* 6 - wait for the remainder of the publish */

```

[↑ Back to docs](mqtt_h_docs.md)

### `MQTT_REMAINING_LENGTH`

```
  MQTT_FIRST,             /* 0 */
  MQTT_REMAINING_LENGTH,  /* 1 */
  MQTT_CONNACK,           /* 2 */
```

[↑ Back to docs](mqtt_h_docs.md)

### `MQTT_SUBACK`

```
  MQTT_CONNACK,           /* 2 */
  MQTT_SUBACK,            /* 3 */
  MQTT_SUBACK_COMING,     /* 4 - the SUBACK remainder */
```

[↑ Back to docs](mqtt_h_docs.md)

### `MQTT_SUBACK_COMING`

```
  MQTT_SUBACK,            /* 3 */
  MQTT_SUBACK_COMING,     /* 4 - the SUBACK remainder */
  MQTT_PUBWAIT,    /* 5 - wait for publish */
```

[↑ Back to docs](mqtt_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)

### `mqtt_conn`

```

struct mqtt_conn {
  enum mqttstate state;
```

[↑ Back to docs](mqtt_h_docs.md)

### `mqttstate`

```

enum mqttstate {
  MQTT_FIRST,             /* 0 */
```

[↑ Back to docs](mqtt_h_docs.md)


## N

### `never`

```

  MQTT_NOSTATE /* 7 - never used an actual state */
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `nextstate`

```
  enum mqttstate state;
  enum mqttstate nextstate; /* switch to this after remaining length is
                               done */
```

[↑ Back to docs](mqtt_h_docs.md)

### `npacket`

```
  /* when receiving */
  size_t npacket; /* byte counter */
  unsigned char firstbyte;
```

[↑ Back to docs](mqtt_h_docs.md)

### `nsend`

```
  char *sendleftovers;
  size_t nsend; /* size of sendleftovers */

```

[↑ Back to docs](mqtt_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](mqtt_h_docs.md)

### `packet`

```
                               done */
  unsigned int packetid;
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `packetid`

```
                               done */
  unsigned int packetid;
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_h_docs.md)

### `pkt_hd`

```
  struct dynbuf recvbuf;
  unsigned char pkt_hd[4]; /* for decoding the arriving packet length */
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `protocol`

```

/* protocol-specific transfer-related data */
struct MQTT {
```

[↑ Back to docs](mqtt_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)

### `receiving`

```

  /* when receiving */
  size_t npacket; /* byte counter */
```

[↑ Back to docs](mqtt_h_docs.md)

### `recvbuf`

```
  size_t remaining_length;
  struct dynbuf recvbuf;
  unsigned char pkt_hd[4]; /* for decoding the arriving packet length */
```

[↑ Back to docs](mqtt_h_docs.md)

### `related`

```

/* protocol-specific transfer-related data */
struct MQTT {
```

[↑ Back to docs](mqtt_h_docs.md)

### `remainder`

```
  MQTT_SUBACK,            /* 3 */
  MQTT_SUBACK_COMING,     /* 4 - the SUBACK remainder */
  MQTT_PUBWAIT,    /* 5 - wait for publish */
```

[↑ Back to docs](mqtt_h_docs.md)

### `remaining`

```
  enum mqttstate state;
  enum mqttstate nextstate; /* switch to this after remaining length is
                               done */
```

[↑ Back to docs](mqtt_h_docs.md)

### `remaining_length`

```
  unsigned char firstbyte;
  size_t remaining_length;
  struct dynbuf recvbuf;
```

[↑ Back to docs](mqtt_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `SUBACK`

```
  MQTT_CONNACK,           /* 2 */
  MQTT_SUBACK,            /* 3 */
  MQTT_SUBACK_COMING,     /* 4 - the SUBACK remainder */
```

[↑ Back to docs](mqtt_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Björn Stenberg, <bjorn@haxx.se>
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)

### `sendleftovers`

```
struct MQTT {
  char *sendleftovers;
  size_t nsend; /* size of sendleftovers */
```

[↑ Back to docs](mqtt_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)

### `size`

```
  char *sendleftovers;
  size_t nsend; /* size of sendleftovers */

```

[↑ Back to docs](mqtt_h_docs.md)

### `size_t`

```
  char *sendleftovers;
  size_t nsend; /* size of sendleftovers */

```

[↑ Back to docs](mqtt_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)

### `specific`

```

/* protocol-specific transfer-related data */
struct MQTT {
```

[↑ Back to docs](mqtt_h_docs.md)

### `state`

```

enum mqttstate {
  MQTT_FIRST,             /* 0 */
```

[↑ Back to docs](mqtt_h_docs.md)

### `struct`

```
#ifndef CURL_DISABLE_MQTT
extern const struct Curl_handler Curl_handler_mqtt;
#endif
```

[↑ Back to docs](mqtt_h_docs.md)

### `switch`

```
  enum mqttstate state;
  enum mqttstate nextstate; /* switch to this after remaining length is
                               done */
```

[↑ Back to docs](mqtt_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)

### `transfer`

```

/* protocol-specific transfer-related data */
struct MQTT {
```

[↑ Back to docs](mqtt_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mqtt_h_docs.md)

### `unsigned`

```
                               done */
  unsigned int packetid;
};
```

[↑ Back to docs](mqtt_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)

### `used`

```

  MQTT_NOSTATE /* 7 - never used an actual state */
};
```

[↑ Back to docs](mqtt_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mqtt_h_docs.md)

### `wait`

```
  MQTT_SUBACK_COMING,     /* 4 - the SUBACK remainder */
  MQTT_PUBWAIT,    /* 5 - wait for publish */
  MQTT_PUB_REMAIN,  /* 6 - wait for the remaind...
```

[↑ Back to docs](mqtt_h_docs.md)

### `when`

```

  /* when receiving */
  size_t npacket; /* byte counter */
```

[↑ Back to docs](mqtt_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mqtt_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mqtt_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mqtt_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mqtt_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
