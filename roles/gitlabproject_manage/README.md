# Gitlab Project Manage Role

Ansible role to manage GitLab projects, including Create, Update, Delete (CUD) operations, importing templates from Artifactory, and listing projects.

## Requirements

- `community.general` collection
- Python `requests` library (for `uri` and `community.general.gitlab_project` modules)

## Role Variables

All options are exposed via variables. Undefined variables are ignored and not handled as empty strings (except required variables which fail early if missing).

| Variable | Required for | Default | Description |
|---|---|---|---|
| `playbook_action` | All | None | Action to perform: `gitlabprj_cud`, `gitlabimp_c`, `gitlabprjlist_get` |
| `gitlab_url` | All | `https://gitlab.com` | GitLab instance URL |
| `gitlab_token` | All | None | GitLab API Personal Access Token |
| `project_name` | `gitlabprj_cud` | None | Name of the project to manage |
| `project_state` | `gitlabprj_cud` | `present` | State of the project (`present` or `absent`) |
| `project_import` | Optional | None | Direct URL to import project during creation |
| `visibility` | Optional | None | Visibility level (e.g., `private`, `public`, `internal`) |
| `merge_method` | Optional | None | Merge method (e.g., `ff`, `merge`, `rebase_merge`) |
| `artifactory_url`| `gitlabimp_c` | None | Base URL of Artifactory |
| `project_template`| `gitlabimp_c` | None | Tar.gz archive name of the template |
| `gitlab_projects_output_file` | `gitlabprjlist_get` | `/tmp/gitlab_projects.json` | Path to save JSON output |

## Example Playbook

```yaml
- name: Manage GitLab
  hosts: localhost
  tasks:
    - name: Create project
      include_role:
        name: gitlabproject_manage
      vars:
        playbook_action: 'gitlabprj_cud'
        gitlab_token: 'YOUR_TOKEN' # Use appropriate vault or env var
        project_name: 'my-new-project'
        visibility: 'private'
```
