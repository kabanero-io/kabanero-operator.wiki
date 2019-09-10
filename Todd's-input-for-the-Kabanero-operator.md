* Specify repository URL in the Kabanero document (object) to point to cloned, customized index.yaml for the master collection
* In `kabanero crd` specify:
  - git `group or organization` in the `organization` field
  - specify `git team(s)` name(s) in the `teams` field
  - specify the `namespace(s)` in the `namespaces` field
  - specify the `api github url` in the `apiurl` field

 @tim.kaczynski is this one single CRD for the Kab operator?