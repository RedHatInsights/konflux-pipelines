# IQE Plugin Konflux Pipelines

Shared Konflux build pipelines for `iqe-*-plugin` images published to
`quay.io/redhat-services-prod/insights-management-tenant/iqe-plugins/`.
Plugin repos reference these pipelines remotely via a pinned tag rather than
embedding a full inline `pipelineSpec`.

## Pipelines

| Event | Pipeline | File |
|---|---|---|
| Push to default branch and calver tags (`refs/tags/v*`) | `iqe-plugin-push` | [`iqe-plugin-push.yaml`](iqe-plugin-push.yaml) |
| Pull request / merge request | `docker-build-oci-ta` | [`../docker-build-oci-ta.yaml`](../docker-build-oci-ta.yaml) — no IQE-specific file |

`iqe-plugin-push` extends `docker-build-oci-ta` with an inline `compute-labels`
task that stamps a non-empty OCI `version` label on every build — required by the
`iqe-plugins` ReleasePlanAdmission which uses `{{ labels.version }}` in its image
tag templates. On tag-triggered runs the label is set to the calver tag
(e.g. `v2026.12.14.0`); on branch pushes it falls back to the short commit SHA.
PR images are ephemeral and never reach the Release Service, so no custom pipeline
is needed on that side.

## Onboarding a new plugin

### Prerequisites

1. The plugin repo has a `Dockerfile` building `FROM quay.io/redhat-services-prod/insights-management-tenant/iqe-core/iqe-base:latest`
2. A Konflux Component entry exists in `konflux-release-data`
3. The plugin is listed in the `iqe-plugins-prod` ReleasePlanAdmission

### Step 1 — Add `.tekton/` files to the plugin repo

Replace `<plugin>`, `<default-branch>`, and `<ref>` throughout.
Find the default branch with `git remote show origin | grep "HEAD branch"`.
Pin `<ref>` to a release tag (e.g. `v1.81.0`) so MintMaker auto-bumps it via PR.

**`.tekton/<plugin>-push.yaml`**

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  annotations:
    build.appstudio.openshift.io/repo: https://gitlab.cee.redhat.com/insights-qe/<plugin>/-/tree/{{revision}}
    build.appstudio.redhat.com/commit_sha: '{{revision}}'
    build.appstudio.redhat.com/target_branch: '{{target_branch}}'
    pipelinesascode.tekton.dev/cancel-in-progress: "false"
    pipelinesascode.tekton.dev/max-keep-runs: "3"
    pipelinesascode.tekton.dev/on-event: "[push]"
    pipelinesascode.tekton.dev/on-target-branch: "[<default-branch>, refs/tags/v*]"
    pipelinesascode.tekton.dev/pipeline: >-
      https://github.com/RedHatInsights/konflux-pipelines/raw/<ref>/pipelines/iqe/iqe-plugin-push.yaml
  labels:
    appstudio.openshift.io/application: iqe-plugins
    appstudio.openshift.io/component: <plugin>
    pipelines.appstudio.openshift.io/type: build
  name: <plugin>-on-push
  namespace: insights-management-tenant
spec:
  params:
  - name: git-url
    value: '{{source_url}}'
  - name: revision
    value: '{{revision}}'
  - name: output-image
    value: quay.io/redhat-user-workloads/insights-management-tenant/iqe-plugins/<plugin>:{{revision}}
  - name: target-branch
    value: '{{target_branch}}'
  pipelineRef:
    name: iqe-plugin-push
  taskRunTemplate:
    serviceAccountName: build-pipeline-<plugin>
  workspaces:
  - name: git-auth
    secret:
      secretName: '{{ git_auth_secret }}'
status: {}
```

**`.tekton/<plugin>-pull-request.yaml`**

```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  annotations:
    build.appstudio.openshift.io/repo: https://gitlab.cee.redhat.com/insights-qe/<plugin>/-/tree/{{revision}}
    build.appstudio.redhat.com/commit_sha: '{{revision}}'
    build.appstudio.redhat.com/pull_request_number: '{{pull_request_number}}'
    build.appstudio.redhat.com/target_branch: '{{target_branch}}'
    pipelinesascode.tekton.dev/cancel-in-progress: "true"
    pipelinesascode.tekton.dev/max-keep-runs: "3"
    pipelinesascode.tekton.dev/on-cel-expression: event == "pull_request" && target_branch == "<default-branch>"
    pipelinesascode.tekton.dev/pipeline: >-
      https://github.com/RedHatInsights/konflux-pipelines/raw/<ref>/pipelines/docker-build-oci-ta.yaml
  labels:
    appstudio.openshift.io/application: iqe-plugins
    appstudio.openshift.io/component: <plugin>
    pipelines.appstudio.openshift.io/type: build
  name: <plugin>-on-pull-request
  namespace: insights-management-tenant
spec:
  params:
  - name: git-url
    value: '{{source_url}}'
  - name: revision
    value: '{{revision}}'
  - name: output-image
    value: quay.io/redhat-user-workloads/insights-management-tenant/iqe-plugins/<plugin>:on-pr-{{revision}}
  - name: image-expires-after
    value: 5d
  - name: build-source-image
    value: "false"
  - name: skip-sast-coverity-check
    value: "true"
  pipelineRef:
    name: docker-build-oci-ta
  taskRunTemplate:
    serviceAccountName: build-pipeline-<plugin>
  workspaces:
  - name: git-auth
    secret:
      secretName: '{{ git_auth_secret }}'
status: {}
```

### Step 2 — Add Component entry in `konflux-release-data`

Create `tenants-config/cluster/stone-prod-p02/tenants/insights-management-tenant/iqe/<plugin>.yaml`:

```yaml
apiVersion: appstudio.redhat.com/v1alpha1
kind: Component
metadata:
  name: <plugin>
  annotations:
    build.appstudio.openshift.io/request: configure-pac
    build.appstudio.openshift.io/pipeline: '{"name":"docker-build-oci-ta","bundle":"latest"}'
    git-provider: gitlab
    git-provider-url: https://gitlab.cee.redhat.com
    image-controller.appstudio.redhat.com/update-component-image: 'true'
spec:
  application: iqe-plugins
  componentName: <plugin>
  skipGitOpsResourceGeneration: true
  source:
    git:
      revision: <default-branch>
      url: https://gitlab.cee.redhat.com/insights-qe/<plugin>.git
      dockerfileUrl: Dockerfile
      context: ./
---
apiVersion: appstudio.redhat.com/v1alpha1
kind: ImageRepository
metadata:
  annotations:
    image-controller.appstudio.redhat.com/update-component-image: 'true'
  name: <plugin>
  namespace: insights-management-tenant
  labels:
    appstudio.redhat.com/application: iqe-plugins
    appstudio.redhat.com/component: <plugin>
spec:
  image:
    name: insights-management-tenant/iqe-plugins/<plugin>
    visibility: private
  notifications:
    - config:
        url: https://bombino.api.redhat.com/v1/sbom/quay/push
      event: repo_push
      method: webhook
      title: SBOM-event-to-Bombino
---
apiVersion: appstudio.redhat.com/v1beta2
kind: IntegrationTestScenario
metadata:
  name: <plugin>-enterprise-contract
  namespace: insights-management-tenant
spec:
  params:
    - name: POLICY_CONFIGURATION
      value: rhtap-releng-tenant/registry-insights-management-iqe-core-prod
    - name: SINGLE_COMPONENT
      value: 'true'
  application: iqe-plugins
  contexts:
    # component_<plugin> matches both push and pull_request Snapshots
    # (see Konflux docs: testing/integration/choosing-contexts), so each
    # plugin gets its own Enterprise Contract gate that only runs for
    # its own builds.
    - description: Component Testing
      name: component_<plugin>
  resolverRef:
    params:
      - name: url
        value: 'https://github.com/conforma/tekton-catalog'
      - name: revision
        value: main
      - name: pathInRepo
        value: pipelines/enterprise-contract/0.1/enterprise-contract.yaml
    resolver: git
```

Add the component to `kustomization.yaml` in the same directory:

```yaml
resources:
  - iqe/<plugin>.yaml
```

### Step 3 — Register in the ReleasePlanAdmission

Add an entry to `mapping.components` in
`config/stone-prod-p02.hjvn.p1/service/ReleasePlanAdmission/insights-management/iqe-plugins-prod.yaml`:

```yaml
        - name: <plugin>
          public: false
          repositories:
            - url: "quay.io/redhat-services-prod/insights-management-tenant/iqe-plugins/<plugin>"
              tags:
                - latest
                - "{{ git_sha }}"
                - "{{ labels.version }}"
          pushSourceContainer: false
```

### Step 4 — Open PRs

1. PR to **`konflux-release-data`** with the Component and RPA changes (Steps 2–3)
2. PR to the **plugin repo** adding the two `.tekton/` files (Step 1)

Merge the `konflux-release-data` PR first so the Component is registered before
the first PipelineRun fires.

## Maintenance

Task bundle SHAs in `iqe-plugin-push.yaml` are bumped automatically by MintMaker
([automerge enabled](https://github.com/RedHatInsights/konflux-pipelines/pull/263)) —
zero-touch. Plugin repos that pin the pipeline URL to a release tag receive
MintMaker bump PRs automatically when a new release is published.
