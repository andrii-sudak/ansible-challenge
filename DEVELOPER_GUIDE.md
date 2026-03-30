# Developer Guide - Extending GitLab Role

This guide explains how to add new features or manage additional GitLab resources using this role.

## Official Documentation Reference
Before adding new API requests, refer to the following official resources:
- **Ansible Module**: [community.general.gitlab_project](https://docs.ansible.com/projects/ansible/latest/collections/community/general/gitlab_project_module.html)
- **GitLab API**: [GitLab REST API Documentation](https://docs.gitlab.com/ee/api/rest/)

## How to Extend Functionality

To add a new GitLab operation (e.g., "Manage Branch Protection" or "Add Project Hook"):

1.  **Create Task File**: Create a new file in `roles/gitlabproject_manage/tasks/<action_name>.yml`.
2.  **Add Assertions**: Start the file with `ansible.builtin.assert` to validate specific mandatory variables for this action.
3.  **Implement API Request**: Use either the `community.general.gitlab_*` modules (which wrap the API) or the `ansible.builtin.uri` module for direct REST API requests.
4.  **Register Action**: Add your new action name to the allowed list in `roles/gitlabproject_manage/tasks/main.yml`:
    ```yaml
    - name: Validate mandatory variables for action
      ansible.builtin.assert:
        that:
          - playbook_action in ['gitlabprj_cud', 'gitlabimp_c', 'gitlabprjlist_get', '<your_action_name>']
    ```
5.  **Set Defaults**: Define any new optional variables in `roles/gitlabproject_manage/defaults/main.yml`.
6.  **Add to Playbook**: Update `playbook.yml` to expose the new action to the user or CI/CD pipelines.

## Reliability Standards
When adding new tasks, ensure you include:
- `retries: 5`
- `delay: 10`
- `until: <success_condition>` 

This ensures the role remains stable in transient network conditions.
