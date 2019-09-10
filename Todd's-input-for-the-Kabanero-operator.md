* Specify repository URL in the Kabanero document (object) to point to cloned, customized index.yaml for the master collection
* In `kabanero crd` specify:
  - git `group or organization` in the `organization` field
  - git `team name(s)` in the `teams` field
  - the `api github url` in the `apiurl` field . (is this still needed? since it's already specified on the above collections URL)
  - the kabanero `namespace(s)` in the `namespaces` field
  

 @tim.kaczynski is this only one single CRD for the Kab operator to get updated?