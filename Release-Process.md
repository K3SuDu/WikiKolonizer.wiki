# Release - is release to all the existing clients.
# How the version numbers are choosen  
# What is Green Corridor and how all changes move via 
## Testing (Daily) 
## -> Staging  
## => Demo server 
## =>> Production servers of all clients 

=== (DO Not push code to production without proper approvals) === 
 
# Choosing candidates for next release and creating a milestone. 
# Send a mail to all clients with list of bugs addressed in newer release.

=== Release === 
[[PastRelease]]

# Security Vulnerabilities version bump to be done.
# When a release is done we choose the next candidates 
# Decide the milestone date. ( As of 29 Apr : its a 15 days cycle) 
# Add bugs that are to be included in release and setup milestone
# All these bugs are assigned to the Prod Team Manager 
# Prod team manager assignes the bugs to individual team members. (Triaging)
# Everyday the developer pulls the fresh code from main repo. 
# All Development is done on the local desktop/laptop and branches are created locally if required. 
# Every developer to push the changed code back in main repo. ( this will be pulled in the daily staging server) 
# Every Weekend on Friday the code is pulled on the UAT server.
# Version number is decided which should show prominently. Along with release notes.  
# 5 days before release the code is pushed to Production for main testing.
# Post successful testing for all bugs in the milestone and ensuring that no new bugs are introduced t
# Release is pushed to all the current clients in the production 
## For this we need to take database backup and application backup in case client wants to revert back to their original instance. (work on this)


==== Checklist of things before every release ==== 
# All issues are assigned to their rightful owners
# All issues in the milestone  should have closed by dev and closed on staging and closed on demo/prod tag 
# In next release cycle will improve process by linking the commits to bug number ( as told by mamnoon) 


# Videos after every release.
