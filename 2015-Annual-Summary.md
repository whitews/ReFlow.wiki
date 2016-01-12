Changes since Oct 2014

### Oct 2014

* Started PR visualization for clustering output
  * Features: heat map, color coded clusters, cluster toggling, etc.
* Updated dependency: d3 (3.4.13)
* Update to Django 1.7 (no more South migrations!)

### Nov 2014

* Allow specifying comp for PR and store used comp with PR
* Added compensation APIs
* More usability tweaks to PR viz (cluster toggling, disable animation, parallel plot)
* consolidation of ng controller dependencies to a ModelService
* added interface for project admins to manage project users

### Dec 2014

* continuation of ModelService conversion
* interface for managing Workers
* FCS upload optimizations: don't attempt upload of already uploaded files
 
### Jan 2015

* option to view FCS metadata for uploaded samples
* PR wizard: show summary of inputs in last step & don't select time or null parameters by default
* PR detail: show list of samples chosen
* added table sorting to most tables
* create/manage new ReFlow users
* allow users to change their password
* re-design overall look & feel of entire site (cleaner & and more efficient use of space)
* new model for cell subset labels and cluster labels for applying them to clusters

### Feb 2015

* remove deprecated angular dependency ui-select2, use ui-select instead
* continue implemented labeling of clusters


