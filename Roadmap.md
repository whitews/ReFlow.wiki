### Merge develop -> master

**Target: August 8th, 2014**

* CHORE: ~~update ReFlowRESTClient~~ **done**
* CHORE: ~~update ReFlowWorker~~
    * ~~switch analysis to arcsinh from logicle~~ **done**
* CHORE: ~~ProjectPanel -> PanelTemplate refactoring/migration~~ **done**

### 1.0 Release

**Target: January 9th, 2015**

* BUGFIX: ~~Fix re-direction after logout and better handling of session timeout~~ **done**
* BUGFIX: ~~If sample is mis-categorized, there is no way to delete the site panel (auto-delete?)~~ **done**
* CHORE: Improve setup/deployment of JS files...concat/minify (Grunt?)
* CHORE: ~~Migrate reflowService calls from controllers to ModelService~~ **done**
* CHORE: Deleting samples should delete the related files on filesystem
* ENHANCEMENT: ~~Table sorting for all views with tables~~ **done**
* FEATURE: ~~Process Request output visualization~~  **done**
* FEATURE: Visualize samples (Sample Detail?)
* FEATURE: On-line compensation (what role do comp beads play here?)
* FEATURE: ~~Allow users to change password~~  **done**
* FEATURE: ~~Create mechanism for adding new users~~  **done**

### 1.1 Release

**Target: February 20th, 2014**

* CHORE: implement dependency checking for managing project dependency versions/updates (gemnasium?)
* CHORE: start TDD and create coverage timeline
* ENHANCEMENT: Add multi-deletion for samples and bead samples
* ENHANCEMENT: Better dashboard page (synopsis of project updates since last login?)
* FEATURE: Export clean FCS files (per file)

### 1.2 Release

**Target: April 2015**

* CHORE: 20% test coverage
* ENHANCEMENT: bulk clean FCS export

### 2.0 Milestones

**Target: Summer 2015**

* CHORE: 90% test coverage
* FEATURE: User notifications / inbox / messaging system
* FEATURE: Inline editing ???
* FEATURE: Online gating
* FEATURE: Animated gating sequence / strategy
* FEATURE: Automatically create gating strategy from clustering results