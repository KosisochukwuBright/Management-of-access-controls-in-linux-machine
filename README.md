
## MANAGEMENT OF ACCESS CONTROLS IN LINUX MACHINE
## Access control assists in maintaining the integrity, confidentiality, and availability of the information and resources.
## The principles of access control describe the access permission levels of users in detail. By enabling the access control process, the security of processes and resources can be ensured. 
## With the screenshots below and their descriptions, I tried to explain each step i took in this project. I explained what the command or action does, why it's used in the context of access control, and any relevant output or implications inferred from standard Linux behavior. This is a common workflow for demonstrating user management, group assignments, file/directory creation, ownership changes, and permission settings in Linux, often using tools like useradd, groupadd, usermod, chmod, and chown. These steps, i practised on ubuntu inside VMware, with root privileges.

##  Step 1: Turn on the Attacker Machine-1 Virtual Machine
Action:Power on a virtual machine named "Attacker Machine-1."
Explanation: This sets an isolated Linux environment for testing access controls without affecting a production system. Virtual machines are ideal for security projects like this, as they allow simulating attacks or permission scenarios safely. Once powered on, you can access the terminal to begin administrative tasks. ![](./img/01.Turn_on_the_Attacker_Machine-1_virtual_machine..png)

## Step 2: In the Terminal Window, Type sudo su and Press Enter to Run Programs as the Root User
Action: Entered sudo su to switch to the root user.
Explanation: sudo elevates privileges temporarily, and su switches users (to root by default). This grants full administrative access, which is necessary for creating users, groups, and modifying system files. Without root, you'd get permission denied errors. Note: You'll likely be prompted for your current user's password. Best practice is to use sudo for individual commands instead of staying as root to minimize risks, but for a demo, this works.
![](./img/02.In_the_Terminal_window_type_sudo_su_and_press_Enter_to_run_programs_as_the_root_user..png)

## Step 3: Now Type useradd testuser01 and Press Enter to Create a New User
Action: Ran useradd testuser01.
Explanation: The useradd command creates a new user account named "testuser01." By default, it sets up a home directory (e.g., /home/testuser01) and assigns a unique user ID (UID). This is the foundation of access control—users are the basic entities to which permissions are assigned. No password is set yet, so the account is locked until Step 4.
![](./img/03.Now_type_useradd_testuser01_and_press_Enter_to_create_a_new_user..png)

## Step 4: Type passwd testuser01 and Press Enter to Set Password for the User (testuser01)
Action: Ran passwd testuser01 and set a password (e.g., something like "test@123" based on later steps).
Explanation: passwd sets or changes a user's password. You'll be prompted to enter and confirm the password. This unlocks the account, allowing login. In access control, passwords enforce authentication, preventing unauthorized access. Weak passwords (like "test@123") are for demos only—use strong ones in real scenarios.
![](./img/04.Type_passwd_testuser01_and_press_Enter_to_set_password_for_the_user_(testuser01).png)

## Step 5: Similarly Perform Steps 3-4 to Create Another User Account with Username testuser02 and Password test@123
Action: Repeated useradd testuser02 and passwd testuser02 with password "test@123."
Explanation: This creates a second user for comparison in access demos. Multiple users allow testing group-based permissions and ownership. Now you have two isolated accounts, each with their own home directories and potential for different privilege levels.
![](./img/05.Similarly_perform_steps_7-9_to_create_another_user_account_with_username_testuser02_and_passwordtest@123..png)

## Step 6: Now We Shall Create a New Group. For This, Type groupadd admin and Press Enter
Action: Ran groupadd admin.
Explanation: groupadd creates a new group named "admin." Groups bundle users for shared permissions (e.g., on files/directories). This "admin" group could represent users with elevated access, like system administrators. Groups have unique group IDs (GIDs) and are stored in /etc/group.
![](./img/06.Now_we_shall_create_a_new_group_For_this_type_groupadd_admin_and_press_Enter..png)

Step 7: Similarly Create Another Group Named "team" by Issuing the Command groupadd team

Action: Ran groupadd team.
Explanation: Creates a "team" group, perhaps for collaborative users. This allows demonstrating how different groups can have varying access to the same resources, a key aspect of Linux's discretionary access control (DAC) model.
![](./img/07.Similarly_create_another_group_named_team_by_issuing_the_command_groupadd_team.png)


## Step 8: In the Terminal Window, Type usermod -aG admin testuser01 and Press Enter to Add User testuser01 to the "admin" Group, and -aG team to Add testuser02
Action: Ran usermod -aG admin testuser01 and presumably usermod -aG team testuser02 (based on the description).
Explanation: usermod modifies user accounts. The -aG flags append (-a) the user to the specified group (-G) without removing existing groups. This assigns testuser01 to "admin" (for admin privileges) and testuser02 to "team" (for team-level access). Users can belong to multiple groups, inheriting the most permissive access.
![](./img/08.In_the_terminal_window_type_usermod-aG_admin_testuser01_and_press_Enter_to_add_user_testuser01_to_the_admin_group_and_aG_team_to_add_testuser02.png)

## Step 9: Type id testuser01 and Press Enter to Verify That testuser01 Has Been Added to the "admin" Group
Action: Ran id testuser01.
Explanation: id displays user and group info (UID, GID, groups). Output would show something like uid=1001(testuser01) gid=1001(testuser01) groups=1001(testuser01),1002(admin). This confirms the group addition, ensuring your access control setup is correct.
![](./img/09.Type_id_testuser01_and_press_Enter_to_verify_that_testuser01_has_been_added_to_the_admin_group.png)

## Step 10: Similarly, Type id testuser02 and Press Enter to Verify That testuser02 Has Been Added to the "team" Group
Action: Ran id testuser02.
Explanation: Similar to Step 9, this verifies testuser02's membership in "team" (e.g., output: uid=1002(testuser02) gid=1002(testuser02) groups=1002(testuser02),1003(team)). Verification steps like this are crucial in projects to debug permission issues.
![](./img/10.Similarly,_type_id_testuser02_and_press_Enter_to_verify_that_testuser02_has_been_added_to_the_team_group..png)

Im doing a project on manage access controls in linux machine i want you to use the screenshot below to give me a step by step explanatory of each step that i took:01.Turn_on_the_Attacker_Machine-1_virtual_machine..png
 02.In_the_Terminal_window_type_sudo_su_and_press_Enter_to_run_programs_as_the_root_user..png
 03.Now_type_useradd_testuser01_and_press_Enter_to_create_a_new_user..png
'04.Type_passwd_testuser01_and_press_Enter_to_set_password_for_the_user_(testuser01).png'
'05.Similarly_perform_steps_7-9_to_create_another_user_account_with_username_testuser02_and_passwordtest@123..png'
 06.Now_we_shall_create_a_new_group_For_this_type_groupadd_admin_and_press_Enter..png
 07.Similarly_create_another_group_named_team_by_issuing_the_command_groupadd_team.png
 08.In_the_terminal_window_type_usermod-aG_admin_testuser01_and_press_Enter_to_add_user_testuser01_to_the_admin_group_and_aG_team_to_add_testuser02.png
 09.Type_id_testuser01_and_press_Enter_to_verify_that_testuser01_has_been_added_to_the_admin_group.png
 10.Similarly,_type_id_testuser02_and_press_Enter_to_verify_that_testuser02_has_been_added_to_the_team_group..png
 11.Now,_we_will_create_directories_and_files_to_demonstrate_how_the_permissions_are_applied_to_them_by_executing_the_following_command_to_create_3_directories.png
 12.Now,_execute_the_following_commands_to_create_two_files.png
 13.Now,*we_will_execute_the_following_commands_to_change_the_directory_ownership_to_specific_users_and_groups.png
 14.Type_ls-ld_testdirectory_SecProjects_and_press_Enter_to_display_the_users_and_groups_associated_with_testdirectory_SecProjects_and_Teamprojects.png
'15a.For_testuser01_In_the_terminal_window_type_chmod_u=rwx_g=rwx_o-r_testdirectory_SecProjects_and_press_Enter..png'
 15b.Table_showing_accesslevel_directory_user_group_for_testuser01.png
'16a.For_Testuser02_In_the_terminal_window_type_chmod_u=rwx_g=rwx_o-r_testdirectory_SecProjects_and_press_Enter.png'
 16b.Table_showing_accesslevel_directory_user_group_for_testuser02.png
'17.After_creating_user_accounts_we_test_them_by_Clicking_on_the_Add_icon*(+)_present_on_top-left_corner_of_the_Terminal_window_to_open_another_terminal.png'
 18.In_the_new_terminal_type_su_tester02_and_enter_a_password_field_appears_enter_password_and_press_enter.png
 19a.In_the_terminal_type_cd_testdirectorySecProjects_and_enter_to_navigate_to_the_SecProjects_directory_having_with_only_admin_privileges.png
 19b.According_to_the_permissions_specified_in_step26_it_can_be_observed_that_testuser02_does_not_have_access_to_the_directory_content_of_testuser01.The_testuser02_is_a_normal_user_with_limited_access_whereas_testuser01_has-admin_level_privileges.pngStep-by-Step Explanation of Managing Access Controls in Linux
Based on the provided screenshots and their descriptions, I'll walk you through each step you took in your project. I'll explain what the command or action does, why it's used in the context of access control, and any relevant output or implications (inferred from standard Linux behavior, as the screenshots illustrate the process). This is a common workflow for demonstrating user management, group assignments, file/directory creation, ownership changes, and permission settings in Linux, often using tools like useradd, groupadd, usermod, chmod, and chown. These steps assume you're working in a virtual machine environment (e.g., via VirtualBox or VMware) with root privileges.
Step 1: Turn on the Attacker Machine-1 Virtual Machine

Action: You powered on a virtual machine named "Attacker Machine-1."
Explanation: This sets up your isolated Linux environment for testing access controls without affecting a production system. Virtual machines are ideal for security projects like this, as they allow simulating attacks or permission scenarios safely. Once powered on, you can access the terminal to begin administrative tasks.

Step 2: In the Terminal Window, Type sudo su and Press Enter to Run Programs as the Root User

Action: Entered sudo su to switch to the root user.
Explanation: sudo elevates privileges temporarily, and su switches users (to root by default). This grants full administrative access, which is necessary for creating users, groups, and modifying system files. Without root, you'd get permission denied errors. Note: You'll likely be prompted for your current user's password. Best practice is to use sudo for individual commands instead of staying as root to minimize risks, but for a demo, this works.

Step 3: Now Type useradd testuser01 and Press Enter to Create a New User

Action: Ran useradd testuser01.
Explanation: The useradd command creates a new user account named "testuser01." By default, it sets up a home directory (e.g., /home/testuser01) and assigns a unique user ID (UID). This is the foundation of access control—users are the basic entities to which permissions are assigned. No password is set yet, so the account is locked until Step 4.

Step 4: Type passwd testuser01 and Press Enter to Set Password for the User (testuser01)

Action: Ran passwd testuser01 and set a password (e.g., something like "test@123" based on later steps).
Explanation: passwd sets or changes a user's password. You'll be prompted to enter and confirm the password. This unlocks the account, allowing login. In access control, passwords enforce authentication, preventing unauthorized access. Weak passwords (like "test@123") are for demos only—use strong ones in real scenarios.

Step 5: Similarly Perform Steps 3-4 to Create Another User Account with Username testuser02 and Password test@123

Action: Repeated useradd testuser02 and passwd testuser02 with password "test@123."
Explanation: This creates a second user for comparison in access demos. Multiple users allow testing group-based permissions and ownership. Now you have two isolated accounts, each with their own home directories and potential for different privilege levels.

Step 6: Now We Shall Create a New Group. For This, Type groupadd admin and Press Enter

Action: Ran groupadd admin.
Explanation: groupadd creates a new group named "admin." Groups bundle users for shared permissions (e.g., on files/directories). This "admin" group could represent users with elevated access, like system administrators. Groups have unique group IDs (GIDs) and are stored in /etc/group.

Step 7: Similarly Create Another Group Named "team" by Issuing the Command groupadd team

Action: Ran groupadd team.
Explanation: Creates a "team" group, perhaps for collaborative users. This allows demonstrating how different groups can have varying access to the same resources, a key aspect of Linux's discretionary access control (DAC) model.

Step 8: In the Terminal Window, Type usermod -aG admin testuser01 and Press Enter to Add User testuser01 to the "admin" Group, and -aG team to Add testuser02

Action: Ran usermod -aG admin testuser01 and presumably usermod -aG team testuser02 (based on the description).
Explanation: usermod modifies user accounts. The -aG flags append (-a) the user to the specified group (-G) without removing existing groups. This assigns testuser01 to "admin" (for admin privileges) and testuser02 to "team" (for team-level access). Users can belong to multiple groups, inheriting the most permissive access.

Step 9: Type id testuser01 and Press Enter to Verify That testuser01 Has Been Added to the "admin" Group

Action: Ran id testuser01.
Explanation: id displays user and group info (UID, GID, groups). Output would show something like uid=1001(testuser01) gid=1001(testuser01) groups=1001(testuser01),1002(admin). This confirms the group addition, ensuring your access control setup is correct.

Step 10: Similarly, Type id testuser02 and Press Enter to Verify That testuser02 Has Been Added to the "team" Group

Action: Ran id testuser02.
Explanation: Similar to Step 9, this verifies testuser02's membership in "team" (e.g., output: uid=1002(testuser02) gid=1002(testuser02) groups=1002(testuser02),1003(team)). Verification steps like this are crucial in projects to debug permission issues.

## Step 11: Now, We Will Create Directories and Files to Demonstrate How the Permissions Are Applied to Them by Executing the Following Command to Create 3 Directories
Action: Presumably ran commands like mkdir testdirectory, mkdir SecProjects, mkdir Teamprojects (inferred from later steps).
Explanation: mkdir creates directories. These serve as test resources for applying ownership and permissions. In access control, directories can have user/group ownership, and permissions dictate who can read/write/execute (enter) them.
![](./img/11.Now,_we_will_create_directories_and_files_to_demonstrate_how_the_permissions_are_applied_to_them_by_executing_the_following_command_to_create_3_directories.png)

## Step 12: Now, Execute the Following Commands to Create Two Files
Action: Presumably ran touch file1.txt and touch file2.txt (or similar, placed in the directories).
Explanation: touch creates empty files. Files are used to demo finer-grained permissions (e.g., read/write but not execute). This builds on directories to show how access controls apply to different resource types.
![](./img/12.Now,_execute_the_following_commands_to_create_two_files.png)

## Step 13: Now, We Will Execute the Following Commands to Change the Directory Ownership to Specific Users and Groups
Action: Likely ran chown testuser01:admin testdirectory/SecProjects and similar for others (e.g., chown testuser02:team Teamprojects).
Explanation: chown changes ownership (user:group). This assigns "SecProjects" to testuser01 and "admin" group, restricting access based on ownership. It's a core way to enforce "need-to-know" in multi-user systems.
![](./img/13.Now,_we_will_execute_the_following_commands_to_change_the_directory_ownership_to_specific_users_and_groups.png)

## Step 14: Type ls -ld testdirectory SecProjects and Press Enter to Display the Users and Groups Associated with testdirectory, SecProjects, and Teamprojects
Action: Ran ls -ld testdirectory SecProjects (and possibly others).
Explanation: ls -l lists details; -d shows directory info without contents. Output shows permissions, owner, group (e.g., drwxr-xr-x 2 testuser01 admin ... SecProjects). This verifies ownership changes before setting permissions.
![](./img/14.Type_ls-ld_testdirectory_SecProjects_and_press_Enter_to_display_the_users_and_groups_associated_with_testdirectory_SecProjects_and_Teamprojects.png)


## Step 15a: For testuser01, In the Terminal Window, Type chmod u=rwx g=rwx o-r testdirectory/SecProjects and Press Enter
Action: Ran chmod u=rwx g=rwx o-r testdirectory/SecProjects.
Explanation: chmod changes permissions. u=rwx gives user (owner) read/write/execute; g=rwx gives group full access; o-r removes read for others. This makes "SecProjects" fully accessible to testuser01 and "admin" group, but restricts outsiders.
![](./img/15a.For_testuser01_In_the_terminal_window_type_chmod_u=rwx_g=rwx_o-r_testdirectory_SecProjects_and_press_Enter..png)


## Step 15b: Table Showing Access Level Directory User Group for testuser01
Explanation: This screenshot likely shows a table summarizing permissions (e.g., User: rwx, Group: rwx, Others: --- for "SecProjects"). It visualizes how testuser01 (as owner/admin) has full control, demonstrating effective access control.
![](./img/15b.Table_showing_accesslevel_directory_user_group_for_testuser01.png)

## Step 16a: For testuser02, In the Terminal Window, Type chmod u=rwx g=rwx o-r testdirectory/SecProjects and Press Enter
Action: Ran the same chmod but perhaps on a different directory or as a comparison (description says for "SecProjects," but context implies for "Teamprojects" or testing).
Explanation: Similar to 15a, but tailored for testuser02. If applied to "SecProjects," it would override previous settings—likely a demo of changes. Ensures "team" group has access to their resources.
![](./img/16a.For_Testuser02_In_the_terminal_window_type_chmod_u=rwx_g=rwx_o-r_testdirectory_SecProjects_and_press_Enter.png)

## Step 16b: Table Showing Access Level Directory User Group for testuser02
Explanation: Similar to 15b, this table would show testuser02's access (e.g., full for their owned directories, limited elsewhere), highlighting group-based restriction.
![](./img/16b.Table_showing_accesslevel_directory_user_group_for_testuser02.png)

## Step 17: After Creating User Accounts, We Test Them by Clicking on the Add Icon (+) Present on Top-Left Corner of the Terminal Window to Open Another Terminal
Action: Opened a new terminal tab/window.
Explanation: This allows testing as a different user without logging out. Multi-terminal setup is useful for simulating concurrent users in access control demos.
![](./img/17.After_creating_user_accounts_we_test_them_by_Clicking_on_the_Add_icon_(+)_present_on_top-left_corner_of_the_Terminal_window_to_open_another_terminal.png)

## Step 18: In the New Terminal, Type su testuser02 and Enter; a Password Field Appears, Enter Password and Press Enter
Action: Ran su testuser02 and entered "test@123."
Explanation: su switches to testuser02. This tests the account by logging in as that user, dropping root privileges to verify real-world access.
![](./img/18.In_the_new_terminal_type_su_tester02_and_enter_a_password_field_appears_enter_password_and_press_enter.png)

## Step 19a: In the Terminal, Type cd testdirectory/SecProjects and Enter to Navigate to the "SecProjects" Directory Having with Only Admin Privileges
Action: Ran cd testdirectory/SecProjects.
Explanation: cd changes directory. As testuser02 (not in "admin"), this should fail if permissions restrict others, demonstrating enforcement.
![](./img/19a.In_the_terminal_type_cd_testdirectorySecProjects_and_enter_to_navigate_to_the_SecProjects_directory_having_with_only_admin_privileges.png)

## Step 19b: According to the Permissions Specified in Step 15, It Can Be Observed That testuser02 Does Not Have Access to the Directory Content of testuser01. The testuser02 Is a Normal User with Limited Access Whereas testuser01 Has Admin-Level Privileges
Explanation: This shows the access denial (e.g., "Permission denied" error). It proves the setup: testuser02 can't enter "SecProjects" due to o-r (others no read/execute). This is the culmination of your project, illustrating how users/groups/permissions prevent unauthorized access in Linux.
![](./img/19b.According_to_the_permissions_specified_in_step26_it_can_be_observed_that_testuser02_does_not_have_access_to_the_directory_content_of_testuser01.The_testuser02_is_a_normal_user_with_limited_access_whereas_testuser01_has-admin_level_privileges.png)

## SUMMARY
As described above, the root user can create multiple user accounts on the same machine with different level of access permissions,
thereby, preventing the system and resources from unauthorized access.
This concludes the demonstration of implementing access control policies in Linux machine.

