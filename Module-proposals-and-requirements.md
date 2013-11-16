# Gitlab Modules

There is talk about making Gitlab more modular in order to better select functionality needed by different people.

Before we go out and re-write Gitlab to be entirely modular I'd like to gather information about what modules are planned/proposed, and more importantly, what they'd need from Gitlab to function properly.

Please copy the following template and let us know what you'd need from Gitlab to write a successful module.

## Sample Module Proposal

### Description

My module will do this and that and allow users to be 200% more productive.

### Requirements

 * What does your module need from Gitlab?
 * Does it require hooks? If so, where?
 * Does it require an API? If so, what?

## Time Tracking plugin

It would allow tracking of time spent on issues and commits – either as a standalone option, or as a bridge for external time trackers (like [Freckle](http://letsfreckle.com/) or [Harvest](http://www.getharvest.com/)).

### Stand alone time tracker

This option means that time tracker would be completely self-contained and integrated into GitLab, it could work the same way as [Redmine's time tracking](http://www.redmine.org/projects/redmine/wiki/RedmineTimeTracking).

#### Requirements

* Custom models with migrations (could be handled through Engines)
* Additional fields for issues – to enter the time spent on issue (hooks)
* Additional pages both on Dashboard and Project with navigation links – for time overview and reports
* Possibly additional permissions for roles

### External time tracker

Data would be sent to external tracker from specially formatted text in commit message or issue. For example, in Freckle, [you can add time from commit](http://mir.aculo.us/2009/10/12/instant-time-tracking-from-git-commit-messages/) by entering e.g. `f:15` (15 minutes). This is already possible in GitLab using web hooks.

There should be also an option to enter the time into comment on an issue or wall. This means to either provide an API for comments or notify external from callback (e.g. using ActiveRecord's `after_commit`).

#### Requirements

* Hook into ActiveRecord callbacks **or** (better) API for comments **or** (the best) API for events, like [GitHub's events API](http://developer.github.com/v3/events/) – bonus points for PubSub mechanism to eliminate polling
* View hooks to inject additional JavaScript (e.g. to highlight special tags or provide help for users)

## Metrics Plugin (API)

### Description

This is more a API proposal. As a repository owner, I would like to enable a metrics gathering plugin to my repository, the same way I can enable integration with external services like Gitlab CI, Travis, etc. As part of the API, it should be created some sort of meta-class that all plugins inherit and delegate metrics storage to the API.

Rendering metrics should be part of "core API", like "graphs, lists, data-tables, etc".

Metrics plugin will work locally instead of with external services, and will run per-commit. You can find many examples of metric plugins on metric_fu.

Ideally this could be part of CI... but as CI is going to be merged to gitlab in the future, I believe that I should make it here.

### Requirements

 * Core Metrics API subsystem (one or more meta-classes with basic structure for scheduling and executing external task to gather metrics and basic normalized structure to store diffferent types of metrics).
 * I do believe it will happen more or less like to Gitlab CI integration (per commit hook)