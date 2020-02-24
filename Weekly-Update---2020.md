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