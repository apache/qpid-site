;;
;; Licensed to the Apache Software Foundation (ASF) under one
;; or more contributor license agreements.  See the NOTICE file
;; distributed with this work for additional information
;; regarding copyright ownership.  The ASF licenses this file
;; to you under the Apache License, Version 2.0 (the
;; "License"); you may not use this file except in compliance
;; with the License.  You may obtain a copy of the License at
;;
;;   http://www.apache.org/licenses/LICENSE-2.0
;;
;; Unless required by applicable law or agreed to in writing,
;; software distributed under the License is distributed on an
;; "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
;; KIND, either express or implied.  See the License for the
;; specific language governing permissions and limitations
;; under the License.
;;

# Qpid ProtonJ2 1.6.0 Release Notes

Proton is a high-performance, lightweight messaging library. More
about [Qpid Proton]({{site_url}}/proton/index.html).

For more information about this release, including download links and
documentation, see the [release overview](index.html).


## New features and improvements

 - [PROTON-3006](https://issues.apache.org/jira/browse/PROTON-3006) - [protonj2] Fix some edge case issue in ranged disposition handling

## Bugs fixed

 - [PROTON-3003](https://issues.apache.org/jira/browse/PROTON-3003) - [protonj2] Senders sharing a session are not notified when a flow for another link reopens the session window
 - [PROTON-3004](https://issues.apache.org/jira/browse/PROTON-3004) - [protonj2] Locally closed Session or Link is recreated on reconnect when close was not acknowledged by the remote
 - [PROTON-3005](https://issues.apache.org/jira/browse/PROTON-3005) - [protonj2] Issues in ProtonBuffer lead to differing behaviors across implementations
 - [PROTON-3011](https://issues.apache.org/jira/browse/PROTON-3011) - [protonj2] Fix issues recovering connection resources during failover
 - [PROTON-3012](https://issues.apache.org/jira/browse/PROTON-3012) - [protonj2] Encoded map scanning tools can fail under certain conditions
 - [PROTON-3013](https://issues.apache.org/jira/browse/PROTON-3013) - [protonj2] Stream sender can omit delivery annotations
 - [PROTON-3014](https://issues.apache.org/jira/browse/PROTON-3014) - [protonj2] Cleanup some codec edge cases and add more testing
 - [PROTON-3015](https://issues.apache.org/jira/browse/PROTON-3015) - [protonj2] Fix stream receiver stalls on zero sized data sections
 - [PROTON-3016](https://issues.apache.org/jira/browse/PROTON-3016) - [protonj2] Engine starting event loop can loop forever

## Tasks

 - [PROTON-3017](https://issues.apache.org/jira/browse/PROTON-3017) - [protonj2] Update mockito to latest release
 - [PROTON-3018](https://issues.apache.org/jira/browse/PROTON-3018) - [protonj2] Update netty to latest release