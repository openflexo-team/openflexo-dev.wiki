## Issue management

Currently we use an old Jira (https://bugs.openflexo.org). We should change that!

The first possible strategy would be to upgrade our Jira version. Santiago wrote a ticket at Atlassian to ask whether there would be a possible path to keep data while catching up with upstream.

The second strategy would be to migrate to github issues. This entails:
1. Extracting information from the Jira, and importing it in each github project
2. Change the crash management code to use github API
3. To define a process for managing sprint across several github project
