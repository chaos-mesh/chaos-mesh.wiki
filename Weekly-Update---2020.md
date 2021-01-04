## Weekly Update (Dec,28 - 2021,Jan,03) 
*   **Enhancements**
    * [Merge] Refactor: dashboard homepage and some visible changes [#1285](https://github.com/chaos-mesh/chaos-mesh/pull/1285)
    * [Merge] Add authority for archive experiments and events [#1261](https://github.com/chaos-mesh/chaos-mesh/pull/1261) 

*   Others 
    * [Merge] Chore: update adopters [#1335](https://github.com/chaos-mesh/chaos-mesh/pull/1335)
    * [Merge] Add qps and burst flag for rest.Config [#1336](https://github.com/chaos-mesh/chaos-mesh/pull/1336)

## Weekly Update (Dec,21 - Dec,27)
*   **Enhancements**
    * [Merge] Chaosdaemon: make more TC filters work [#1309](https://github.com/chaos-mesh/chaos-mesh/pull/1309) [#1325](https://github.com/chaos-mesh/chaos-mesh/pull/1325) 

*   **Bugfixes**
    * [Merge] E2E: modify stable repo for e2e helm [#1315](https://github.com/chaos-mesh/chaos-mesh/pull/1315)
    * [Merge] Fix: error keys processing and unset ns selectors [#1323](https://github.com/chaos-mesh/chaos-mesh/pull/1323)

*   Others 
    * [Merge] Integration test: minor update on delay network [#1312](https://github.com/chaos-mesh/chaos-mesh/pull/1312)
    * [Merge] Conditional compilation for arm64 [#1311](https://github.com/chaos-mesh/chaos-mesh/pull/1311)

## Weekly Update (Dec,14 - Dec,20)
*   **Enhancements**
    * [Merge] Implement chaosctl tool for print debug info [#1074](https://github.com/chaos-mesh/chaos-mesh/pull/1074)
    * [Merge] Make selector support expression selectors [#1277](https://github.com/chaos-mesh/chaos-mesh/pull/1277) 

*   **Bugfixes** 
    * [Merge] Scheduler: fix error `nextRecover shouldn't be later than nextStart` [#1284](https://github.com/chaos-mesh/chaos-mesh/pull/1284)
    * [Merge] Fix invalid metadata name in helm chart files [#1294](https://github.com/chaos-mesh/chaos-mesh/pull/1294)

*   Others 
    * [Merge] Improve gitVersion format [#1297](https://github.com/chaos-mesh/chaos-mesh/pull/1297) 
    * [Merge] Easier twophase controller [#1221](https://github.com/chaos-mesh/chaos-mesh/pull/1221)

## Weekly Update (Dec,07 - Dec,13)
*   **Enhancements** 
    * [Merge] Dashboard: support set the config to disable token [#1249](https://github.com/chaos-mesh/chaos-mesh/pull/1249)
    * [Merge] Add configuring dashboard service type to helm chart [#1042](https://github.com/chaos-mesh/chaos-mesh/pull/1042)  

*   **Bugfixes**
    * [Merge] Fix: missing append pods in foreach [#1263](https://github.com/chaos-mesh/chaos-mesh/pull/1263)
    * [Merge] Fix swagger API [#1269](https://github.com/chaos-mesh/chaos-mesh/pull/1269)

*   Others
    * [Merge] Remove duplicate "GenerateNPods" [#1252](https://github.com/chaos-mesh/chaos-mesh/pull/1252)
    * [Merge] Enable UI and swagger API in “local_up_chaos_mesh.sh” [#1271](https://github.com/chaos-mesh/chaos-mesh/pull/1271)

## Weekly Update (Nov,30 - Dec,06)

*   **Enhancements** 
    * [Merge] Make network device configuration [#1242](https://github.com/chaos-mesh/chaos-mesh/pull/1242) 
    * [Merge] Dashboard support token [#1188](https://github.com/chaos-mesh/chaos-mesh/pull/1188) 

*   **Bugfixes**
    * [Merge] Fix networkchaos/iochaos recover slow [#1215](https://github.com/chaos-mesh/chaos-mesh/pull/1215)
    * [Merge] Fix chaos-dashboard can’t set an immediate job [#1233](https://github.com/chaos-mesh/chaos-mesh/pull/1233)
    * [Merge] Fix: clear SearchTrigger keyMap eagerly [#1237](https://github.com/chaos-mesh/chaos-mesh/pull/1237) 

*   Others
    * [Merge] Connect daemon through endpoint [#1206](https://github.com/chaos-mesh/chaos-mesh/pull/1206)
    * [Merge] Handling errors returned from setup webhook [#1232](https://github.com/chaos-mesh/chaos-mesh/pull/1232)
    * [Merge] Expose DaemonServer struct [#1248](https://github.com/chaos-mesh/chaos-mesh/pull/1248)
    * [Merge] Generate structural schema [#1236](https://github.com/chaos-mesh/chaos-mesh/pull/1236)

## Weekly Update (Nov,23 - Nov,29)
*   **Enhancements** 
    * [Merge] Implement the JVM chaos CRD API [#1138](https://github.com/chaos-mesh/chaos-mesh/pull/1138) [#1126](https://github.com/chaos-mesh/chaos-mesh/pull/1126)  

*   **Bugfixes**
    * [Merge] Fix: init TargetScope to prevent panic [#1210](https://github.com/chaos-mesh/chaos-mesh/pull/1210)
    * [Merge] Fix: supplement mapstructure renaming [#1212](https://github.com/chaos-mesh/chaos-mesh/pull/1212)
    * [Merge] Fix: always parse attr when creating IOChaos [#1223](https://github.com/chaos-mesh/chaos-mesh/pull/1223)

*   Others
    * [Merge] e2e test: add a flag to skip install chaos-mesh [#1213](https://github.com/chaos-mesh/chaos-mesh/pull/1213)
    * [Merge] Add unit tests for events [#1189](https://github.com/chaos-mesh/chaos-mesh/pull/1189)
    * [Merge] Add e2e test for DNS chaos [#1139](https://github.com/chaos-mesh/chaos-mesh/pull/1139)
    * [Merge] Some minor updates [#1198](https://github.com/chaos-mesh/chaos-mesh/pull/1198) [#1199](https://github.com/chaos-mesh/chaos-mesh/pull/1199) [#1196](https://github.com/chaos-mesh/chaos-mesh/pull/1196) 

## Weekly Update (Nov,16 - Nov,22)

*   **Enhancements** 
    * [Merge] support set protocol for iptables and tc, make it compatible with chaos-daemon [#1179](https://github.com/chaos-mesh/chaos-mesh/pull/1179)  

*   **Bugfixes**
    * [Merge] Fix some bugs about io operation [#1180](https://github.com/chaos-mesh/chaos-mesh/pull/1180) 
    * [Merge] Fix validate bugs in api/v1alpha1 pkg [#1176](https://github.com/chaos-mesh/chaos-mesh/pull/1176) 
    * [Merge] Fix scope and scheduler bugs [#1166](https://github.com/chaos-mesh/chaos-mesh/pull/1166)
    * [Merge] Fix: fetch pods after namespaces changed [#1178](https://github.com/chaos-mesh/chaos-mesh/pull/1178)

*   Others
    * [Merge] Clean some Chaos Mesh pkgs and fix some little bugs [#1186](https://github.com/chaos-mesh/chaos-mesh/pull/1186) [#1185](https://github.com/chaos-mesh/chaos-mesh/pull/1185) [#1176](https://github.com/chaos-mesh/chaos-mesh/pull/1176) [#1192](https://github.com/chaos-mesh/chaos-mesh/pull/1192) 
    * [Merge] Add helm chart options for psp enabled cluster [#1172](https://github.com/chaos-mesh/chaos-mesh/pull/1172) 

## Weekly Update (Nov,09 - Nov,15)

*   **Enhancements** 
    * [Merge] Support container specified iochaos [#1159](https://github.com/chaos-mesh/chaos-mesh/pull/1159)
    * [Merge] Refactor new experiment for follow-up development [#1113](https://github.com/chaos-mesh/chaos-mesh/pull/1113)
    * [Merge] Add networkchaos external targets in dashboard [#1168](https://github.com/chaos-mesh/chaos-mesh/pull/1168)

*   **Bugfixes**
    * [Merge]  Fix duplicate package names [#1164](https://github.com/chaos-mesh/chaos-mesh/pull/1164)
    * [Merge] Fix swagger API [#1161](https://github.com/chaos-mesh/chaos-mesh/pull/1161)
    * [Merge] Fix missing experiment status [#1144](https://github.com/chaos-mesh/chaos-mesh/pull/1144)
    * [Merge] fix: scope and scheduler bugs [#1166](https://github.com/chaos-mesh/chaos-mesh/pull/1166)

*   Others
    * [Merge] Separate common helpers and add mix delay/partition chaos test [#1069](https://github.com/chaos-mesh/chaos-mesh/pull/1069) 
    * [Merge] Support getting event API [#1162](https://github.com/chaos-mesh/chaos-mesh/pull/1162) 
    * [Merge] Refine e2e tests [#1140](https://github.com/chaos-mesh/chaos-mesh/pull/1140)

## Weekly Update (Nov,02 - Nov,08)

*   **Enhancements** 
    * [Merge] Chaos Dashboard: compliable with namespace scoped mode [#1110](https://github.com/chaos-mesh/chaos-mesh/pull/1110)
    * [Merge] Implementation of the DNS chaos [#1039](https://github.com/chaos-mesh/chaos-mesh/pull/1039)

*   **Bugfixes**
    * [Merge] Upgrade toda to 0.1.8 [#1104](https://github.com/chaos-mesh/chaos-mesh/pull/1104)
    * [Merge] Remove privileged and add some capabilities [#1109](https://github.com/chaos-mesh/chaos-mesh/pull/1109)
    * [Merge] Fix build on darwin [#1129](https://github.com/chaos-mesh/chaos-mesh/pull/1129)
    * [Merge] Fix the call order in pkg/fusedev [#1148](https://github.com/chaos-mesh/chaos-mesh/pull/1148)
    * [Merge] Fix: event detail doesn't update [#1142](https://github.com/chaos-mesh/chaos-mesh/pull/1142)
    * [Merge] Fix: missing experiment status used in dashboard [#1144](https://github.com/chaos-mesh/chaos-mesh/pull/1144)

## Weekly Update (Oct,26 - Nov,01) 

*   **Enhancements** 
    * [Merge] Use YAML format as experiment description [#1029](https://github.com/chaos-mesh/chaos-mesh/pull/1029)
    * [Merge] Add global search for events, experiments, and archives [#1034](https://github.com/chaos-mesh/chaos-mesh/pull/1034)

*   **Bugfixes**
    * [Merge] Update API response and add the response to POST/PUT request [#1106](https://github.com/chaos-mesh/chaos-mesh/pull/1106) 
    * [Merge] Fix error handling in chaos-dashboard to avoid panic [#1103](https://github.com/chaos-mesh/chaos-mesh/pull/1103)
    * [Merge] Fix dashboard crash due to “reflect.IsZero” [#1097](https://github.com/chaos-mesh/chaos-mesh/pull/1097)

## Weekly Update (Oct,19 - Oct,25) 
*   **Bugfixes**
    * [Merge] Import more db drivers to fix the issue that MySQL can’t be used db store [#1075](https://github.com/chaos-mesh/chaos-mesh/pull/1075) 
    * [Merge] Chaos Dashboard: fix missing partition action [#1062](https://github.com/chaos-mesh/chaos-mesh/pull/1062)

*   Others
    * [Merge] Optimize local development install script [#1026](https://github.com/chaos-mesh/chaos-mesh/pull/1026) 
    * [Merge] Transfer website to a single repo [#1089](https://github.com/chaos-mesh/chaos-mesh/pull/1089)
    * [Merge] Show adoptions on chaos mesh website [#1084](https://github.com/chaos-mesh/chaos-mesh/pull/1084) 
    * [Merge] Add pprof register and config option for chaos dashboard [#1071](https://github.com/chaos-mesh/chaos-mesh/pull/1071) 
    * [Merge] Update  documents and readme  [#1061](https://github.com/chaos-mesh/chaos-mesh/pull/1061) [#1055](https://github.com/chaos-mesh/chaos-mesh/pull/1055) [#1066](https://github.com/chaos-mesh/chaos-mesh/pull/1066) [#1088](https://github.com/chaos-mesh/chaos-mesh/pull/1088) [#1090](https://github.com/chaos-mesh/chaos-mesh/pull/1090)

## Weekly Update (Oct,12 - Oct,18)

*   **Enhancements** 
    * [Merge] Add a new CRD DNS chaos, and implement this CRD's API [#935](https://github.com/chaos-mesh/chaos-mesh/pull/935)

*   **Bugfixes** 
    * [Merge] NetworkChaos: use iptables to classify packets [#1031](https://github.com/chaos-mesh/chaos-mesh/pull/1031)
    * [Merge] Fix: key identity problem [#1040](https://github.com/chaos-mesh/chaos-mesh/pull/1040)

*   Others
    * [Merge] Add host-network flag in install.sh [#954](https://github.com/chaos-mesh/chaos-mesh/pull/954) [#1028](https://github.com/chaos-mesh/chaos-mesh/pull/1028)
    * [Merge] Start local docker registry for building kind cluster if it doesn’t exist [#996](https://github.com/chaos-mesh/chaos-mesh/pull/996)
    * [Merge] Encapsulate controllers [#940](https://github.com/chaos-mesh/chaos-mesh/pull/940)
    * [Merge] Add error message in detail page [#1046](https://github.com/chaos-mesh/chaos-mesh/pull/1046)
    * [Merge] Add an action for integration test [#1030](https://github.com/chaos-mesh/chaos-mesh/pull/1030)

## Weekly Update (Oct,05 - Oct,11)

*   **Enhancements** 
    * [Merge] Add host-network flag in `install.sh` [#954](https://github.com/chaos-mesh/chaos-mesh/pull/954)

*   **Bugfixes**
    * [Merge] Fix install shell bug [#1028](https://github.com/chaos-mesh/chaos-mesh/pull/1028)

*   Others
    * [Merge] Update documents and website [#1022](https://github.com/chaos-mesh/chaos-mesh/pull/1022) [#1021](https://github.com/chaos-mesh/chaos-mesh/pull/1021) [#1019](https://github.com/chaos-mesh/chaos-mesh/pull/1019)

## Weekly Update (Sep,22 - Oct,04)

*   **Bugfixes**

    * [Merge] Add a check to avoid injectin NetworkChaos on a pod with `hostNetwork:true` [#991](https://github.com/chaos-mesh/chaos-mesh/pull/991) 

*   Others

    * [Merge] Add markdown link checker in CI [#987](https://github.com/chaos-mesh/chaos-mesh/pull/987)
    * [Merge] Add default DOCKER_REGISTRY for Makefile [#995](https://github.com/chaos-mesh/chaos-mesh/pull/995)

## Weekly Update (Sep,21 - Sep,27) 
*   **Enhancements**
    * [Merge] Record the error information on the Chaos object [#922](https://github.com/pingcap/chaos-mesh/pull/922)
    * [Merge] Support namespace scoped chaos [#872](https://github.com/pingcap/chaos-mesh/pull/872)
    * [Merge] Support i18n and dark mode [#898](https://github.com/pingcap/chaos-mesh/pull/898)
    * [Merge] Refactor the API and controller of IoChaos [#826](https://github.com/pingcap/chaos-mesh/pull/826)
    * [Merge] Add pod status in IoChaos [#857](https://github.com/pingcap/chaos-mesh/pull/857) 

*   **Bugfixes**
    * [Merge] Fix the bug caused by the empty target mode [#906](https://github.com/pingcap/chaos-mesh/pull/906)
    * [Merge] Fix incomplete experiments caused by the restart of Chaos Dashboard [#928](https://github.com/pingcap/chaos-mesh/pull/928)
    * [Merge] Fix the abnormal error when deleting chaos object [#942](https://github.com/pingcap/chaos-mesh/pull/942)
    * [Merge] Fix the error in retrying failed NetworkChaos [#949](https://github.com/pingcap/chaos-mesh/pull/949) 
    * [Merge] Fix some little bugs on Chaos Dashboard [#960](https://github.com/pingcap/chaos-mesh/pull/960) [#968](https://github.com/pingcap/chaos-mesh/pull/968)
    * [Merge] Fix multiple events have been recorded [#972](https://github.com/pingcap/chaos-mesh/pull/972)

*   Others
    * [Merge] Refine not found error log when deleting chaos [#943](https://github.com/pingcap/chaos-mesh/pull/943)
    * [Merge] Update Github action [#936](https://github.com/pingcap/chaos-mesh/pull/936) 
    * [Merge] Add a flag to control the version of Chaos Mesh in install.sh [#969](https://github.com/pingcap/chaos-mesh/pull/969)

## Weekly Update (Sep,14 - Sep,20)
*   **Bugfixes**
    * [Merge] Fix invalid usage of cgo/unsafe pointer in TimeChaos [#904](https://github.com/pingcap/chaos-mesh/pull/904)

*   Others
    * [Merge] Add a command to check the install script and use it in CI [#915](https://github.com/pingcap/chaos-mesh/pull/915) 
    * [Merge] Make restart watcher log level down to info [#914](https://github.com/pingcap/chaos-mesh/pull/914) 
    * [Merge] Add the Katacoda tutorial on Chaos Mesh website [#926](https://github.com/pingcap/chaos-mesh/pull/926)

## Weekly Update (Sep,07 - Sep,13)
*   **Enhancements**
    * [Merge] Implement the HTTPChaos crd API [#871](https://github.com/pingcap/chaos-mesh/pull/871)

*   **Bugfixes**
    * [Merge] Add client.Reader in Reconciler to fix fieldSelector [#892](https://github.com/pingcap/chaos-mesh/pull/892) [#894](https://github.com/pingcap/chaos-mesh/pull/894)
    * [Merge] Fix the selectors problem in new experiments scope [#881](https://github.com/pingcap/chaos-mesh/pull/881) 
    * [Merge] Fix go.mod file [#876](https://github.com/pingcap/chaos-mesh/pull/876) 

*   Others
    * [Merge] Refactor: entrance of dashboard-server [#864](https://github.com/pingcap/chaos-mesh/pull/864)
    * [Merge] Add “hostNetwork” option for controller-manager and update doc [#874](https://github.com/pingcap/chaos-mesh/pull/874)
    * [Merge] Upgrade docusarrus and fix doc version [#873](https://github.com/pingcap/chaos-mesh/pull/873) [#883](https://github.com/pingcap/chaos-mesh/pull/883)
    * [Merge] Update the link of the slack channel and GitHub address [#887](https://github.com/pingcap/chaos-mesh/pull/887)
    * [Merge] Update document [#877](https://github.com/pingcap/chaos-mesh/pull/877) [#875](https://github.com/pingcap/chaos-mesh/pull/875)

## Weekly Update (Aug,31 - Sep,06)
*   **Enhancements**
    * [Merge] Add UUID suffix at load experiments [#866](https://github.com/pingcap/chaos-mesh/pull/866)
    * [Merge] Enhance dashboard details [#862](https://github.com/pingcap/chaos-mesh/pull/862)

*   **Bugfixes**
    * [Merge] Fix logic error in building TC command arguments [#865](https://github.com/pingcap/chaos-mesh/pull/865)

*   Others
    * [Merge] Using latest tag instead of v.xx tag when installing Chaos Mesh by master branch [#868](https://github.com/pingcap/chaos-mesh/pull/868)

## Weekly Update (Aug,24 - Aug,30)
*   **Bugfixes**
    * [Merge] Refine the subprocess management [#838](https://github.com/pingcap/chaos-mesh/pull/838)
    * [Merge] Fix corrupted writing in StressChaos [#853](https://github.com/pingcap/chaos-mesh/pull/853)
    * [Merge] Always recreate controller-manager when upgrading through helm [#851](https://github.com/pingcap/chaos-mesh/pull/851) 
    * [Merge] Fix stressChaos empty container name [#846](https://github.com/pingcap/chaos-mesh/pull/846)
    * [Merge] Fix some install script and makefile bugs [#843](https://github.com/pingcap/chaos-mesh/pull/843) [#842](https://github.com/pingcap/chaos-mesh/pull/842) [#840](https://github.com/pingcap/chaos-mesh/pull/840)

## Weekly Update (Aug,17 - Aug,23)
*   **Enhancements**
    * [Merge] Support multiple network chaos [#788](https://github.com/pingcap/chaos-mesh/pull/788)

*   **Bugfixes**
    * [Merge] Check the fields when create or update an experiment [#820](https://github.com/pingcap/chaos-mesh/pull/820)
    * [Merge] Fix: pass the correct value to scope mode fixed [#814](https://github.com/pingcap/chaos-mesh/pull/814)
    * [Merge] Fix: correct update operation in updating stressChaos action [#815](https://github.com/pingcap/chaos-mesh/pull/815)
    * [Merge] Add new experiment from validation [#819](https://github.com/pingcap/chaos-mesh/pull/819)
    * [Merge] Fix experiment status empty error in experiments page [#828](https://github.com/pingcap/chaos-mesh/pull/828)

*   Others
    * [Merge] Add a new document to introduce Chaos Dashboard [#830](https://github.com/pingcap/chaos-mesh/pull/830)
    * [Merge] Update documentation and scripts [#827](https://github.com/pingcap/chaos-mesh/pull/817) [#807](https://github.com/pingcap/chaos-mesh/pull/807) [#813](https://github.com/pingcap/chaos-mesh/pull/813)
    * [Merge] Publish “Building an Automated Testing Framework Based on Chaos Mesh and Argo” blog [#817](https://github.com/pingcap/chaos-mesh/pull/817) [#818](https://github.com/pingcap/chaos-mesh/pull/818)

## Weekly Update (Aug,10 - Aug,16)
*   **Enhancements**
    * [Merge] Use bigheap to inject heap stress [#776](https://github.com/pingcap/chaos-mesh/pull/776)
    * [Merge] Add container name field in StressChaos [#794](https://github.com/pingcap/chaos-mesh/pull/794)

*   **Bugfixes**
    * [Merge] Check nil pointers before “updateOrCreateEvent” [#808](https://github.com/pingcap/chaos-mesh/pull/808)
    * [Merge] Pass correct value to scope mode fixed [#814](https://github.com/pingcap/chaos-mesh/pull/814)
    * [Merge] Correct update peration in updating StressChaos action [#815](https://github.com/pingcap/chaos-mesh/pull/815)

*   Others
    * [Merge] Add GitHub action to upload install script and crd files [#796](https://github.com/pingcap/chaos-mesh/pull/796) [#806](https://github.com/pingcap/chaos-mesh/pull/806)
    * [Merge] Publish “Building an Automated Testing Framework Based on Chaos Mesh and Argo” blog [#817](https://github.com/pingcap/chaos-mesh/pull/817) [#818](https://github.com/pingcap/chaos-mesh/pull/818)

## Weekly Update (Aug,03 - Aug,09)
*   **Enhancements**
    * [Merge] Support selecting pods in new experiment scope [#767](https://github.com/pingcap/chaos-mesh/pull/767)
    * [Merge] Add archive report page [#783](https://github.com/pingcap/chaos-mesh/pull/783)

*   **Bugfixes**
    * [Merge] Fix bugs in network chaos and enrich e2e case [#778](https://github.com/pingcap/chaos-mesh/pull/778)
    * [Merge] Pause before setting cgroup (in stress chaos) [#779](https://github.com/pingcap/chaos-mesh/pull/779)
    * [Merge] Fix usage of pods preview #785
    * [Merge] Add timezone for dashboard and fix PVC in dashboard [#733](https://github.com/pingcap/chaos-mesh/pull/733)
    * [Merge] Add Selector.Pods in exp/detail [#766](https://github.com/pingcap/chaos-mesh/pull/766)
    * [Merge] Fix some minor problems [#786](https://github.com/pingcap/chaos-mesh/pull/786)
    * [Merge] Add UI and Swagger files into Dockerfile [#774](https://github.com/pingcap/chaos-mesh/pull/774)
    * [Merge] Fix build information when to build the binary in docker [#782](https://github.com/pingcap/chaos-mesh/pull/782)

*   Others
    * [Merge] Add v2.0 Roadmap [#777](https://github.com/pingcap/chaos-mesh/pull/777)
    * [Merge] Update document [#699](https://github.com/pingcap/chaos-mesh/pull/699) [#780](https://github.com/pingcap/chaos-mesh/pull/780) [#787](https://github.com/pingcap/chaos-mesh/pull/787)
    * [Merge] Refine build system [#768](https://github.com/pingcap/chaos-mesh/pull/768)
    * [Merge] Update website #765 [#787](https://github.com/pingcap/chaos-mesh/pull/787)
    * [Merge] Add Github and doc links in dashboard [#790](790)

## Weekly Update (July,27 - Aug,02)
*   **Enhancements**
    * [Merge] Support container-wise stress injection [#759](https://github.com/pingcap/chaos-mesh/pull/759) 
    * [Merge] Refine website [#740](https://github.com/pingcap/chaos-mesh/pull/740)

*   **Bugfixes**
    * [Merge] Bug fix for selectPods [#733](https://github.com/pingcap/chaos-mesh/pull/733)
    * [Merge] Update pkg/apiserver/archive/experiment.go [#754](https://github.com/pingcap/chaos-mesh/pull/754)
    * [Merge] Add limit in api/events [#742](https://github.com/pingcap/chaos-mesh/pull/742)
    * [Merge] Fix: api compatibility of dashboard [#752](https://github.com/pingcap/chaos-mesh/pull/752)
    * [Merge] Fix: remove unused stressor in StressChaos [#753](https://github.com/pingcap/chaos-mesh/pull/753)
    * [Merge] Update experiment and some other little features [#758](https://github.com/pingcap/chaos-mesh/pull/758)

*   Others
    * [Merge] Update website [#747](https://github.com/pingcap/chaos-mesh/pull/747) [#760](https://github.com/pingcap/chaos-mesh/pull/760) [#744](https://github.com/pingcap/chaos-mesh/pull/744) [#751](https://github.com/pingcap/chaos-mesh/pull/751)
    * [Merge] Update documents [#741](https://github.com/pingcap/chaos-mesh/pull/741) [#716](https://github.com/pingcap/chaos-mesh/pull/716)
    * [Merge] Public a blog to announce chaos mesh as a CNCF sandbox project [#750](https://github.com/pingcap/chaos-mesh/pull/750)

## Weekly Update (July,20 - July,26)
*   **Enhancements**
    * [Merge] Update overview and experiment relates pages [#712](https://github.com/pingcap/chaos-mesh/pull/712)
    * [Merge] Support filter events by pod name [#725](https://github.com/pingcap/chaos-mesh/pull/725)

*   **Bugfixes**
    * [Merge] Update some experiments related APIs [#713](https://github.com/pingcap/chaos-mesh/pull/713)
    * [Merge] Unify the capitalization in “experiments/state” with the “experiments” interface [#720](https://github.com/pingcap/chaos-mesh/pull/720)
    * [Merge] Omit empty fields in /experiments/detail [#700](https://github.com/pingcap/chaos-mesh/pull/700)
    * [Merge] Chaos-daemon: fix the bug of goroutine leak [#722](https://github.com/pingcap/chaos-mesh/pull/722) 
    * [Merge] Fix version script [#728](https://github.com/pingcap/chaos-mesh/pull/728)

*   Others
    * [Merge] Update project code of conduct [#717](https://github.com/pingcap/chaos-mesh/pull/717)
    * [Merge] Update document #719 #730 [#732](https://github.com/pingcap/chaos-mesh/pull/732) 

## Weekly Update (July,13 - July,19)
*   **Enhancements** 
    * [Merge] Support external target for partition and netem chaos [#680](https://github.com/pingcap/chaos-mesh/pull/680)
    * [Merge] Add stress-ng to target pid namespace [#685](https://github.com/pingcap/chaos-mesh/pull/685)
    * [Merge] Support node selector [#614](https://github.com/pingcap/chaos-mesh/pull/614)
    * [Merge] NetworkChaos on all address of DNS lookup result [#693](https://github.com/pingcap/chaos-mesh/pull/693)
    * [Merge] Update api/events and add filter API [#672](https://github.com/pingcap/chaos-mesh/pull/672) 
    * [Merge] Support create IOChaos/KernelChaos/TimeChaos experiment by UI [#679](https://github.com/pingcap/chaos-mesh/pull/679)

*   **Bugfixes**
    * [Merge] Add target kind in experiments/detail [#703](https://github.com/pingcap/chaos-mesh/pull/703)
    * [Merge] Fix gin dependencies [#698](https://github.com/pingcap/chaos-mesh/pull/698)
    * [Merge] Fix CRD and chaosfs-sidecar URL [#697](https://github.com/pingcap/chaos-mesh/pull/697)
    * [Merge] Fix kubetest2 download link [#701](https://github.com/pingcap/chaos-mesh/pull/701)

*   Others
    * [Merge] Change PingCAP org to chaos mesh org [#706](https://github.com/pingcap/chaos-mesh/pull/706)
    * [Merge] Change Copyright holders to chaos mesh authors [#708](https://github.com/pingcap/chaos-mesh/pull/708)
    * [Merge] Add LF/CNCF Footer [#715](https://github.com/pingcap/chaos-mesh/pull/715)

## Weekly Update (July,6 - July,12)
*   **Enhancements** 
    * [Merge] Add force delete API [#673](https://github.com/pingcap/chaos-mesh/pull/673)
    * [Merge] Store experiment when it was created [#662](https://github.com/pingcap/chaos-mesh/pull/662)

*   Others
    * [Merge] Add a document to describe how to define experiment scope [#678](https://github.com/pingcap/chaos-mesh/pull/678)
    * [Merge] Add a document to show how to simulate multi-data center scenarios [#674](https://github.com/pingcap/chaos-mesh/pull/674)
    * [Merge] Fix document links [#681](https://github.com/pingcap/chaos-mesh/pull/681)


## Weekly Update (June,29 - July,5)
*   **Enhancements** 
    * [Merge] Improve the experiment page and init archives page [#665](https://github.com/pingcap/chaos-mesh/pull/665)  
    * [Merge] Get the detail of archive experiments API [#660](https://github.com/pingcap/chaos-mesh/pull/660) 
    * [Merge] Add a new http fileserver support to support fallback [#656](https://github.com/pingcap/chaos-mesh/pull/656) 
    * [Merge] Support setting protected namespace [#661](https://github.com/pingcap/chaos-mesh/pull/661) 
    * [Merge] Add grace period for pod kill chaos [#663](https://github.com/pingcap/chaos-mesh/pull/663) 

*   **Bugfixes**
    * [Merge] Fix chaos-dashboard panic [#655](https://github.com/pingcap/chaos-mesh/pull/655)
    * [Merge] Fix: relative path’s problem when first rendering [#675](https://github.com/pingcap/chaos-mesh/pull/675) 

*   Others 
    * [Merge] Support using hostNetwork when deploying chaos-daemon [#639](https://github.com/pingcap/chaos-mesh/pull/639) 
    * [Merge] Improve documents [#670](https://github.com/pingcap/chaos-mesh/pull/670) [#659](https://github.com/pingcap/chaos-mesh/pull/659) [#658](https://github.com/pingcap/chaos-mesh/pull/658)

## Weekly Update (June,22 - June,28) 

*   **Enhancements** 
    * [Merge] Add events page [#628](https://github.com/pingcap/chaos-mesh/pull/628) 
    * [Merge] Add annotations and labels API [#634](https://github.com/pingcap/chaos-mesh/pull/634)
    * [Merge] Support listing events by UID [#629](https://github.com/pingcap/chaos-mesh/pull/629) 
    * [Merge] Unified configuration for chaos controller [#613](https://github.com/pingcap/chaos-mesh/pull/613)

*   **Bugfixes**
    * [Merge] Fix swagger params missing [#647](https://github.com/pingcap/chaos-mesh/pull/647) 
    * [Merge] Fix chaos-dashboard panic [#655](https://github.com/pingcap/chaos-mesh/pull/655)

*   Others
    * [Merge] Add code of conduct [#653](https://github.com/pingcap/chaos-mesh/pull/653) 
    * [Merge] Update documentation [#654](https://github.com/pingcap/chaos-mesh/pull/654) 

## Weekly Update (June,15 - June,21)

*   **Enhancements**
    * [Merge] Add UID in events and archive_experiments [#623](https://github.com/pingcap/chaos-mesh/pull/623)
    * [Merge] Store duration field to event table [#592](https://github.com/pingcap/chaos-mesh/pull/592) 
    * [Merge] Add common/labels API [#630](https://github.com/pingcap/chaos-mesh/pull/630) 
    * [Merge] Add waiting phase [#638](https://github.com/pingcap/chaos-mesh/pull/638)
    * [Merge] Add the fallback page and support single page application [#640](https://github.com/pingcap/chaos-mesh/pull/640)

*   **Bugfixes**
    * [Merge] Fix dashboard’s env update on helm upgrade [#626](https://github.com/pingcap/chaos-mesh/pull/626)
    * [Merge] Fix typo and format pr template [#617](https://github.com/pingcap/chaos-mesh/pull/617) 

*   Others
    * [Merge] Update README, logo and make clean [#622](https://github.com/pingcap/chaos-mesh/pull/622) [#624](https://github.com/pingcap/chaos-mesh/pull/624)
    * [Merge] Add a flag to install dependencies only [#631](https://github.com/pingcap/chaos-mesh/pull/631)
    * [Merge] Add contributing guidelines [#632](https://github.com/pingcap/chaos-mesh/pull/632)
    * [Merge] Update dashboard document [#633](https://github.com/pingcap/chaos-mesh/pull/633)

## Weekly Update (June,8 - June,14) 

*   **Enhancements** 
    * [Merge] UI: enhance layout in different screen [#612](https://github.com/pingcap/chaos-mesh/pull/612)
    * [Merge] Delete experiments, pod_records and events whose finish time exceeds TTL [#583](https://github.com/pingcap/chaos-mesh/pull/583) 
    * [Merge] Define an environment variables config struct for chaos controller [#598](https://github.com/pingcap/chaos-mesh/pull/598)

*   **Bugfixes**
    * [Merge] Fix UI: only schedule mode in pod(container)-kill [#597](https://github.com/pingcap/chaos-mesh/pull/597)
    * [Merge] Fix UI: save container_name [#603](https://github.com/pingcap/chaos-mesh/pull/603) 
    * [Merge] Fix missing Error check in e2e test [#585](https://github.com/pingcap/chaos-mesh/pull/585)

*   Others
    * [Merge] Bump golang version to latest [#600](https://github.com/pingcap/chaos-mesh/pull/600)
    * [Merge] Add ingress for dashboard [#601](https://github.com/pingcap/chaos-mesh/pull/601)
    * [Merge] Update e2e test util to kubetest [#587](https://github.com/pingcap/chaos-mesh/pull/587)
    * [Merge] Add documentation to the new IOChaos template mechanism [#545](https://github.com/pingcap/chaos-mesh/pull/545)
    * [Merge] Fix typo in doc [#605](https://github.com/pingcap/chaos-mesh/pull/605) 
    * [Merge] Update make ensure-all in development doc [#607](https://github.com/pingcap/chaos-mesh/pull/607)
    * [Merge] Remove the useless image [#624](https://github.com/pingcap/chaos-mesh/pull/624)
    * [Merge] Update reademe and logo [#622](https://github.com/pingcap/chaos-mesh/pull/622)
    * [Merge] Add website of Chaos Mesh( https://chaos-mesh.org) [#604](https://github.com/pingcap/chaos-mesh/pull/604) [#616](https://github.com/pingcap/chaos-mesh/pull/616)  

## Weekly Update (June,1 - June,7)

*   **Enhancements** 
    * [Merge] Implement experiment detail, update experiment, filter pods [#564](https://github.com/pingcap/chaos-mesh/pull/564) [#570](https://github.com/pingcap/chaos-mesh/pull/570) [#556](https://github.com/pingcap/chaos-mesh/pull/556) 
    * [Merge] Support creating the experiment by the dashboard UI [#577](https://github.com/pingcap/chaos-mesh/pull/577) 
    * [Merge] Support show the experiment lists and detail on dashboard UI [#593](https://github.com/pingcap/chaos-mesh/pull/593) [#597](https://github.com/pingcap/chaos-mesh/pull/597)

*   **Bugfixes**
    * [Merge] Fix controller-manager panic [#590](https://github.com/pingcap/chaos-mesh/pull/590) 
    * [Merge] Fix some chaos dashboard bugs [#574](https://github.com/pingcap/chaos-mesh/pull/574) [#575](https://github.com/pingcap/chaos-mesh/pull/575) [#576](https://github.com/pingcap/chaos-mesh/pull/576) [#580](https://github.com/pingcap/chaos-mesh/pull/580) [#578](https://github.com/pingcap/chaos-mesh/pull/578) [#586](https://github.com/pingcap/chaos-mesh/pull/586) [#588](https://github.com/pingcap/chaos-mesh/pull/588) [#582](https://github.com/pingcap/chaos-mesh/pull/582)  

*   Others
    * [Merge] Fix groupimport in CI [#573](https://github.com/pingcap/chaos-mesh/pull/573) 
    * [Merge] Add boilerplate check [#565](https://github.com/pingcap/chaos-mesh/pull/565)
    * [Merge] Support deploying chaos-dashboard by `install.sh` [#584](https://github.com/pingcap/chaos-mesh/pull/584)
    * [Merge] Simplify the deploy of web-show example [#595](https://github.com/pingcap/chaos-mesh/pull/595)

## Weekly Update (May,25 - May,31)

*   **Enhancements**
    * [Merge] Implement chaos dashboard API, including archive/update/pause/restart/delete/query experiments, filter pods, update state and etc  [#558](https://github.com/pingcap/chaos-mesh/pull/558) [#542](https://github.com/pingcap/chaos-mesh/pull/542) [#526](https://github.com/pingcap/chaos-mesh/pull/526) [#559](https://github.com/pingcap/chaos-mesh/pull/559) [#541](https://github.com/pingcap/chaos-mesh/pull/541) [#538](https://github.com/pingcap/chaos-mesh/pull/538) [#546](https://github.com/pingcap/chaos-mesh/pull/546) [#524](https://github.com/pingcap/chaos-mesh/pull/524) [#570](https://github.com/pingcap/chaos-mesh/pull/570) [#564](https://github.com/pingcap/chaos-mesh/pull/564) [#556](https://github.com/pingcap/chaos-mesh/pull/5556) [#572](https://github.com/pingcap/chaos-mesh/pull/572)
    * [Merge] Support deploying chaos dashboard by Helm [#554}(https://github.com/pingcap/chaos-mesh/pull/554)
    * [Merge] Implement the UI of creating a new experiment, experiment list and experiment detail page [#541](https://github.com/pingcap/chaos-mesh/pull/541) 

*   **Bugfixes**
    * [Merge] Fix stale injection config [#548](https://github.com/pingcap/chaos-mesh/pull/548)
    * [Merge] Fix pause resume logic [#479](https://github.com/pingcap/chaos-mesh/pull/579)
    * [Merge] Fix StressChaos CRD [#551](https://github.com/pingcap/chaos-mesh/pull/551)

*   Others 
    * [Merge] StressChaos extension for more stress-ng options [#515](https://github.com/pingcap/chaos-mesh/pull/515)
    * [Merge] Use taily-build and cache `$(GOBIN)` to speed up binary building  [#549](https://github.com/pingcap/chaos-mesh/pull/549) [#555](https://github.com/pingcap/chaos-mesh/pull/555)
    * [Merge] Add metrics for chaos CRD [#528](https://github.com/pingcap/chaos-mesh/pull/528) 
    * [Merge] Force the developer to `make check` before create a PR [#553](https://github.com/pingcap/chaos-mesh/pull/553)
    * [Merge] Some tiny fixes  [#562](https://github.com/pingcap/chaos-mesh/pull/562) [#568](https://github.com/pingcap/chaos-mesh/pull/568) [#567](https://github.com/pingcap/chaos-mesh/pull/567) [#566](https://github.com/pingcap/chaos-mesh/pull/566)

## Weekly Update (May,18 - May,24)

*   **Enhancements**
    * [Merge] Record chaos event to DB store [#507](https://github.com/pingcap/chaos-mesh/pull/507)
    * [Merge] Archive experiment to DB store [#518](https://github.com/pingcap/chaos-mesh/pull/518)
    * [Merge] Use annotation to pause chaos [#517](https://github.com/pingcap/chaos-mesh/pull/517)
    * [Merge] Refactor sidecar ConfigMap [#502](https://github.com/pingcap/chaos-mesh/pull/502) 
    * [Merge] Add swagger UI [#527](https://github.com/pingcap/chaos-mesh/pull/527)
    * [Merge] Use taily-build to speed up binary building [#549](https://github.com/pingcap/chaos-mesh/pull/549)
    * [Merge] Support common, create/delete/list experiment, event, state  API [#499](https://github.com/pingcap/chaos-mesh/pull/499) [#512](https://github.com/pingcap/chaos-mesh/pull/512) [#523](https://github.com/pingcap/chaos-mesh/pull/523) [#525](https://github.com/pingcap/chaos-mesh/pull/525) [#526](https://github.com/pingcap/chaos-mesh/pull/526) [#524](https://github.com/pingcap/chaos-mesh/pull/524) [#532](https://github.com/pingcap/chaos-mesh/pull/532) [#536](https://github.com/pingcap/chaos-mesh/pull/536) [#542](https://github.com/pingcap/chaos-mesh/pull/542) [#538](https://github.com/pingcap/chaos-mesh/pull/538) 

*   **Bugfixes**
    * [Merge] Fix kernel chaos panic [#537](https://github.com/pingcap/chaos-mesh/pull/537)

*   Others 
    * [Merge] Add gen proto script [#519](https://github.com/pingcap/chaos-mesh/pull/519)
    * [Merge] Add injected grpc method [#513](https://github.com/pingcap/chaos-mesh/pull/513)
    * [Merge] Refactor nextStart and nextRecover [#514](https://github.com/pingcap/chaos-mesh/pull/514) [#530](https://github.com/pingcap/chaos-mesh/pull/530) 
    * [Merge] Rename field to pod records [#529](https://github.com/pingcap/chaos-mesh/pull/529)
    * [Merge] Disable ptrace unit test temporarily [#531](https://github.com/pingcap/chaos-mesh/pull/531)
    * [Merge] Refine docs [#505](https://github.com/pingcap/chaos-mesh/pull/505)

## Weekly Update (May,11 - May,17)

*   **Enhancements**
    * [Merge] Support force clean finalizers [#415](https://github.com/pingcap/chaos-mesh/pull/415) [#478](https://github.com/pingcap/chaos-mesh/pull/478) 
    * [Merge] Validate the scheduler [#461](https://github.com/pingcap/chaos-mesh/pull/461)
    * [Merge] Make chaos-server runnable and init store pkg [#472](https://github.com/pingcap/chaos-mesh/pull/472) 
    * [Merge] Support helm-less install [#466](https://github.com/pingcap/chaos-mesh/pull/466) [#506](https://github.com/pingcap/chaos-mesh/pull/506) [#511](https://github.com/pingcap/chaos-mesh/pull/511)
    * [Merge] New UI implementation of creating a new experiment [#481](https://github.com/pingcap/chaos-mesh/pull/481) 

*   Others
    * [Merge] And more e2e tests and improve e2e tests [#449](https://github.com/pingcap/chaos-mesh/pull/449) [#473](https://github.com/pingcap/chaos-mesh/pull/473) [#476](https://github.com/pingcap/chaos-mesh/pull/476) [#504](https://github.com/pingcap/chaos-mesh/pull/504) [#497](https://github.com/pingcap/chaos-mesh/pull/497)
    * [Merge] Update documentation [#469](https://github.com/pingcap/chaos-mesh/pull/469) [#470](https://github.com/pingcap/chaos-mesh/pull/470) [#471](https://github.com/pingcap/chaos-mesh/pull/471) 

## Weekly Update (May,04 - May,10)

*   **Enhancements**
    * [Merge] Use a global config to keep daemon ports [#460](https://github.com/pingcap/chaos-mesh/pull/460)
    * [Merge] Remove hook from helm chart [#459](https://github.com/pingcap/chaos-mesh/pull/459)
    * [Merge] Support force clean finalizer in networkchaos/netem [#415](https://github.com/pingcap/chaos-mesh/pull/415)

*   Others
    * [Merge] Update README.md [#467](https://github.com/pingcap/chaos-mesh/pull/467) [#471](https://github.com/pingcap/chaos-mesh/pull/471)
    * [Merge] Update document [#467](https://github.com/pingcap/chaos-mesh/pull/469) [#470](https://github.com/pingcap/chaos-mesh/pull/470)
    * [Merge] And IOChaos e2e test [#449](https://github.com/pingcap/chaos-mesh/pull/449) 
    * [Merge] Revise e2e port-forward function [#473](https://github.com/pingcap/chaos-mesh/pull/473)
    * [Merge] Replace Nginx application with e2e helper application in pod failure e2e test [#476](https://github.com/pingcap/chaos-mesh/pull/476)


## Weekly Update (Apr,27 - May,03)

*   **Enhancements**
    * [Merge] Init chaos-server component [#419](https://github.com/pingcap/chaos-mesh/pull/419)
    * [Merge] Init chaos-dashboard UI [#445](https://github.com/pingcap/chaos-mesh/pull/445)

*   Others
    * [Merge] Update CI action [#452](https://github.com/pingcap/chaos-mesh/pull/452)

## Weekly Update (Apr,20 - Apr,26)

*   **Enhancements**
    * [Merge] Add a new `StressChaos` to generate plenty of stresses [#332](https://github.com/pingcap/chaos-mesh/pull/332)
    * [Merge] Filter netem related chaos with pod [#403](https://github.com/pingcap/chaos-mesh/pull/403)

*   Others
    * [Merge] Add Github action to run unit test [#438](https://github.com/pingcap/chaos-mesh/pull/438)
    * [Merge] Remove unused mkdir [#436](https://github.com/pingcap/chaos-mesh/pull/436)
    * [Merge] Add more e2e cases [#437](https://github.com/pingcap/chaos-mesh/pull/437) [#440](https://github.com/pingcap/chaos-mesh/pull/440) [#442](https://github.com/pingcap/chaos-mesh/pull/442) [#441](https://github.com/pingcap/chaos-mesh/pull/441)
    * [Merge] Add Gosec to CI check [#421](https://github.com/pingcap/chaos-mesh/pull/421) 
    * [Merge] Add missing namespaces to helm templates [#443](https://github.com/pingcap/chaos-mesh/pull/443) 

## Weekly Update (Apr,13 - Apr,19)

*   **Enhancements**
    * [Merge] Support pause experiments [#370](https://github.com/pingcap/chaos-mesh/pull/370) 

*   Others
    * [Merge] Improve Makefile for prepare for e2e test [#417](https://github.com/pingcap/chaos-mesh/pull/471)
    * [Merge] Format some codes with `gofmt -s` [#428](https://github.com/pingcap/chaos-mesh/pull/428) [#429](https://github.com/pingcap/chaos-mesh/pull/429)
    * [Merge] Add e2e tests into CI [#408](https://github.com/pingcap/chaos-mesh/pull/408)

## Weekly Update (Apr,6 - Apr,12)

*   Others
    * [Merge] Replace logo to Chaos Mesh™ [#410](https://github.com/pingcap/chaos-mesh/pull/410)

## Weekly Update (Mar,30 - Apr,5)

*   **Enhancements**
    * [Merge] Using more Validator and Defaulter, more friendly for user [#387](https://github.com/pingcap/chaos-mesh/pull/387) 
    * [Merge] Add permission to approve certificate on Kubernetes 1.18 [#402](https://github.com/pingcap/chaos-mesh/pull/402) 

*   Others
    * [Merge] Fix test unnamed results of the same type may be confusing warning [#385](https://github.com/pingcap/chaos-mesh/pull/385)   
    * [Merge] Fix wrong filename of .dockerignore [#388](https://github.com/pingcap/chaos-mesh/pull/388) 
    * [Merge] Clarify the usage of the value field in PodChaos [#389](https://github.com/pingcap/chaos-mesh/pull/389)   
    * [Merge] Update Makefile to make building faster and stable [#394](https://github.com/pingcap/chaos-mesh/pull/394) [#395](https://github.com/pingcap/chaos-mesh/pull/395) [#396](https://github.com/pingcap/chaos-mesh/pull/396) 
    * [Merge] Fix chaosfs pseudo random Errno UT [#398](https://github.com/pingcap/chaos-mesh/pull/398) 
    * [Merge] Remove unused code in util file [#397](https://github.com/pingcap/chaos-mesh/pull/397)  

## Weekly Update (Mar,23 - Mar,29)

*   **Enhancements**
    * [Merge] Support bandwidth limit feature [#350](https://github.com/pingcap/chaos-mesh/pull/350)
    * [Merge] Add Netem as new action for applying delay, loss, dup  at same time [#353](https://github.com/pingcap/chaos-mesh/pull/353)

*   **Bugfixes**
    * [Merge] Add post-upgrade hook when helm upgrade [#369](https://github.com/pingcap/chaos-mesh/pull/369)
    * [Merge] Add default value for `caBundle` field [#354](https://github.com/pingcap/chaos-mesh/pull/354)

*   Others
    * [Merge] Calculate time chaos offset automatically [#375](https://github.com/pingcap/chaos-mesh/pull/375)
    * [Merge] Set default value for correlation and jitter of NetworkChaos [#361](https://github.com/pingcap/chaos-mesh/pull/361)
    * [Merge] Add e2e framework #322
    * [Merge] Update controller-gen version v0.2.5 [#359](https://github.com/pingcap/chaos-mesh/pull/359) 
    * [Merge] Support helm3 in `make install` [#360](https://github.com/pingcap/chaos-mesh/pull/360)
    * [Merge] Add build args to make jobs in image-chaos-kernel [#372](https://github.com/pingcap/chaos-mesh/pull/372)
    * [Merge] Build dashboard-server-frontend in docker [#377](https://github.com/pingcap/chaos-mesh/pull/377) 
    * [Merge] Build binary without vet and fmt [#374](https://github.com/pingcap/chaos-mesh/pull/374) 
    * [Merge] Remove scripts directory from `.dockerignore` file [#380](https://github.com/pingcap/chaos-mesh/pull/380)
    * [Merge] Fix wrong filename of .dockerignore [#388](https://github.com/pingcap/chaos-mesh/pull/388)
    * [Merge] Fix test unnamed results of the same type may be confusing warning [#385](https://github.com/pingcap/chaos-mesh/pull/385)

## Weekly Update (Mar,16 - Mar,22)

*   **Enhancements**
    * [Merge] Use webhook.Validator to refactoring validator [#338](https://github.com/pingcap/chaos-mesh/pull/338)

*   **Bugfixes**
    * [Merge] Fix install Chaos Mesh with helm3 on Kubernetes v1.12.8 failed issue [#354](https://github.com/pingcap/chaos-mesh/pull/354) 

*   Others 
    * [Merge] Add unit tests [#337](https://github.com/pingcap/chaos-mesh/pull/337) [#342](https://github.com/pingcap/chaos-mesh/pull/337)
    * [Merge] Update Makefile add groupimports command to `.PHONY` [#343](https://github.com/pingcap/chaos-mesh/pull/343)
    * [Merge] Upgrade front-end dependencies [#339](https://github.com/pingcap/chaos-mesh/pull/339) [#340](https://github.com/pingcap/chaos-mesh/pull/340)
    * [Merge] Add stale github action to close stale issues/prs [#349](https://github.com/pingcap/chaos-mesh/pull/349) 
    * [Merge] Update web-show example [#348](https://github.com/pingcap/chaos-mesh/pull/348)
    * [Merge] Fix a wrong pd iochaos example [#347](https://github.com/pingcap/chaos-mesh/pull/347)
    * [Merge] Add Blog links to README [#364](https://github.com/pingcap/chaos-mesh/pull/364)
    * [Merge] Fix typo and update doc [#351](https://github.com/pingcap/chaos-mesh/pull/351)

## Weekly Update (Mar,9 - Mar,15) 

*   **Enhancements**   
    * [Merge] Use the namespace of chaos object as the default namespace selector [#300](https://github.com/pingcap/chaos-mesh/pull/300)
    * [Merge] Use the `pause` image to inject pod-failure chaos [#323](https://github.com/pingcap/chaos-mesh/pull/323)
    * [Merge] Support multiple containers and multiple processes for time chaos [#325](https://github.com/pingcap/chaos-mesh/pull/325)

*   **Bugfixes**  
    * [Merge] Fix the length of fakeimage in time chaos [#331](https://github.com/pingcap/chaos-mesh/pull/331) 

*   Others 
    * [Merge] Update README [#324](https://github.com/pingcap/chaos-mesh/pull/324)  [#334](https://github.com/pingcap/chaos-mesh/pull/334) [#328](https://github.com/pingcap/chaos-mesh/pull/328) 
    * [Merge] Chaos-daemon DaemonSet to allow Tolerations [#326](https://github.com/pingcap/chaos-mesh/pull/326)
    * [Merge] Disable Kernal chaos by default [#318](https://github.com/pingcap/chaos-mesh/pull/318)
    * [Merge] Lock version in Makefile [#330](https://github.com/pingcap/chaos-mesh/pull/330)
    * [Merge] Add more examples for web-show [#315](https://github.com/pingcap/chaos-mesh/pull/315)
    * [Merge] Add Unit test in `controllers/timechaos` [#314](https://github.com/pingcap/chaos-mesh/pull/314)

## Weekly Update (Mar,2 - Mar,8)

*   **Enhancements**  
    *   [Merge] Support reorder in network delay chaos [#252](https://github.com/pingcap/chaos-mesh/pull/252) 
    *   [Merge] Support kernel chaos [#273](https://github.com/pingcap/chaos-mesh/pull/273) [Key Feature]
    *   [Merge] Support configuring NodeSelectror, Affinity and Tolerations, and you can deploy MySQL more smartly for Chaos Dashboard [#316](https://github.com/pingcap/chaos-mesh/pull/316)

*   **Bugfixes**  
    *    [Merge] Fix unit test failure with proxy [#309](https://github.com/pingcap/chaos-mesh/pull/309)
    *    [Merge] Fix event recorder name [#298](https://github.com/pingcap/chaos-mesh/pull/298) 
    *    [Merge] Reduce the number of kind nodes to avoid creating cluster failures [#311](https://github.com/pingcap/chaos-mesh/pull/311) 

*   Others 
    *    [Merge] Add more chaos examples for web-show application [#315](https://github.com/pingcap/chaos-mesh/pull/315)
    *    [Merge] Disable bpfki by default [#318](https://github.com/pingcap/chaos-mesh/pull/318)
    *    [Merge] Increase the interval time that the `install.sh` checks pod status to optimize the user experience [#308](https://github.com/pingcap/chaos-mesh/pull/308)
    *    [Merge] Support use mirror registry to pull docker image by using `install.sh` [#302](https://github.com/pingcap/chaos-mesh/pull/302) 
    *    [Merge] Add the web-show example [#304](https://github.com/pingcap/chaos-mesh/pull/304) 
    *    [Merge] Use helm3 as a default helm version to install Chaos Mesh in `install.sh` [#306](https://github.com/pingcap/chaos-mesh/pull/306)
    *    [Merge] Fix typo [#296](https://github.com/pingcap/chaos-mesh/pull/296) [#297](https://github.com/pingcap/chaos-mesh/pull/297) 


## Weekly Update (Feb,24 - Mar,1)

*   **Enhancements**
    *   [Merge] Add event recorder to show chaos status [#245](https://github.com/pingcap/chaos-mesh/pull/245)
    *   [Merge] Make clk_id configurable in timechaos [#276](https://github.com/pingcap/chaos-mesh/pull/276)
    *   [Merge] Support cert-manager for certificate management [#277](https://github.com/pingcap/chaos-mesh/pull/277) [#275](https://github.com/pingcap/chaos-mesh/pull/275)
    *   [Merge] Add validate admission webhook for chaos api [#279](https://github.com/pingcap/chaos-mesh/pull/279)
    *   [Merge] Improve unit test coverage [#282](https://github.com/pingcap/chaos-mesh/pull/282) 
    *   [Merge] Add the usage of install.sh in README.md [#247](https://github.com/pingcap/chaos-mesh/pull/247)

*   **Bugfixes** 
    *   [Merge] Fix imagePullPolicy in Chart file [#289](https://github.com/pingcap/chaos-mesh/pull/289)
    *   [Merge] Fix controller receive duplicate chaos request [#285](https://github.com/pingcap/chaos-mesh/pull/285) 
    *   [Merge] Fix event recorder name [#298](https://github.com/pingcap/chaos-mesh/pull/298)

*   Others 
    *   [Merge] Use tools.go to manage tools dependency [#281](https://github.com/pingcap/chaos-mesh/pull/281)
    *   [Merge] Update timechaos document [#284](https://github.com/pingcap/chaos-mesh/pull/284)
    *   [Merge] Fix typo [#287](https://github.com/pingcap/chaos-mesh/pull/287) [#296](https://github.com/pingcap/chaos-mesh/pull/296) [#297](https://github.com/pingcap/chaos-mesh/pull/297)

## Weekly Update (Feb,17 - Feb,23)

*   **Enhancements**
    *   [Merge] Support timechaos [#222](https://github.com/pingcap/chaos-mesh/pull/222)
    *   [Merge] Improve unit test coverage [#232](https://github.com/pingcap/chaos-mesh/pull/232) [#267](https://github.com/pingcap/chaos-mesh/pull/267) [#268](https://github.com/pingcap/chaos-mesh/pull/268) [#271](https://github.com/pingcap/chaos-mesh/pull/271)
    *   [Merge] Make pod/container-kill controlled by twophase controller in scheduler mode [#244](https://github.com/pingcap/chaos-mesh/pull/244)
    *   [Merge] Support pprof in controller and daemon [#251](https://github.com/pingcap/chaos-mesh/pull/251) [#256](https://github.com/pingcap/chaos-mesh/pull/256)

*   Others
    *   [Merge] Makefile refine [#250](https://github.com/pingcap/chaos-mesh/pull/250)
    *   [Merge] Specify target [#249](https://github.com/pingcap/chaos-mesh/pull/249) 
    *   [Merge] Fix `Recursive variable 'PATH'` bug [#255](https://github.com/pingcap/chaos-mesh/pull/255)

## Weekly Update (Feb,10 - Feb,16)

*   **Enhancements**
    *   [Merge] Add annotations in helm chart [#204](https://github.com/pingcap/chaos-mesh/pull/204)
    *   [Merge] Support prometheus metrics in chaos-daemon [#210](https://github.com/pingcap/chaos-mesh/pull/210)
    *   [Merge] Add etcd iochaos example [#224](https://github.com/pingcap/chaos-mesh/pull/224)
    *   [Merge] Add install.sh to install Chaos Mesh [#217](https://github.com/pingcap/chaos-mesh/pull/217)
    *   [Merge] Support continuous mode for IO Chaos [#214](https://github.com/pingcap/chaos-mesh/pull/214)
    *   [Merge] Expose chaos controller metrics in helm chart [#228](https://github.com/pingcap/chaos-mesh/pull/228)
    *   [Merge] Add development guide [#160](https://github.com/pingcap/chaos-mesh/pull/160)
    *   [Merge] Add prometheus in helm chart [#230](https://github.com/pingcap/chaos-mesh/pull/230)
    *   [Merge] Add container kill chaos [#203](https://github.com/pingcap/chaos-mesh/pull/203)

*   **Bugfixes**
    *   [Merge] Fix networkchaos panic caused by duration being nil [#205](https://github.com/pingcap/chaos-mesh/pull/205)
    *   [Merge] Fix errors in `hack/kind-cluster-build.sh` with helm3 [#208](https://github.com/pingcap/chaos-mesh/pull/208)


## Weekly Update (Feb 03, - Feb,09)

*   **Enhancements**
    *   [Merge] NeworkChaos support containerd runtime [#164](https://github.com/pingcap/chaos-mesh/pull/164)
    *   [Merge] Enable helm v3 to install Chaos Mesh  [#168](https://github.com/pingcap/chaos-mesh/pull/168)
    *   [Merge] Add deadline for RPC between controller-manager and chaos-operator [#197](https://github.com/pingcap/chaos-mesh/pull/197)
    *   [Merge] Make PodChaos and NetworkChaos scheduler as optional and support duration chaos [#172](https://github.com/pingcap/chaos-mesh/pull/172) [#175](https://github.com/pingcap/chaos-mesh/pull/175) [#198](https://github.com/pingcap/chaos-mesh/pull/198)
*   **Bugfixes**
    *   [Merge] Fix Chaos Mesh panic when apply chaos but daemon not ready [#177](https://github.com/pingcap/chaos-mesh/pull/177)
    *   [Merge] Fix  a bug when IOChaos support complex inject command [#185](https://github.com/pingcap/chaos-mesh/pull/185)
    *   [Merge] Fix a data race that can make network partition recover fail [#181](https://github.com/pingcap/chaos-mesh/pull/181) 
*   Others
    *   [Merge] Add auto goimports into Makefile and related CI issues and other small modify [#182](https://github.com/pingcap/chaos-mesh/pull/182) [#188](https://github.com/pingcap/chaos-mesh/pull/188) [#195](https://github.com/pingcap/chaos-mesh/pull/195) [#191](https://github.com/pingcap/chaos-mesh/pull/191)
    *   [Merge] Add tiflash configmap [#187](https://github.com/pingcap/chaos-mesh/pull/187)