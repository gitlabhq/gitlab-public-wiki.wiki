GitlabHQ discussion: [[https://github.com/gitlabhq/gitlabhq/issues/1298]]

## Motivation

GitLab is open source, however, the primary user group is focusing on private/commercial projects, which puts it directly against recently released Atlassian Stash. Atlassian products smell like hard vendor lock-in from 10 miles downwind, but enterprise folks go for it anyway because they generally can't be bothered to fully engage in open source - which is close to perfect but misses one or two important features. Stash was released in May 2012 and being super-aggressively promoted among existing JIRA/Confluence clients, making GitLab lose the ground. Atlassian is in pre-**IPO** stage, trying to grab as much market as they can before they go public.

Now, we have two cases. Either GitLab is used for private hobby projects (something really rare, huh?), or getting adopted for commercial use by companies.

For middle sized and large projects, it is very important to have multiple repositories. This is also true for startups, but virtually always for big-head companies. What we want to make clear:

"1 Project = n Repos" is a very important design decision, which is important for a very large spectrum of projects. How this is actually implemented is another question.

As always in software projects, it is much cheaper to make such decisions as early as possible. Therefore I would make this a primary issue.

## Preamble

In an enterprise setting, a project is hardly ever represented by a single repository. Big shops have many teams, teams have multiple projects, and projects have multiple repositories.

A flat list of GitLab repositories grows unmanageable very quickly, imposing obscure naming conventions, making issue tracking difficult, granting/revoking permissions becomes a mess, etc etc

Would be great if future version of Gitlab supported one-to-many relationships between Projects and Repos as seen in Atlassian Stash.

It should be possible to attach issues to whole projects, not only specific repos - it is then up to assigned developer to identify a target repo to apply a fix.

The discussion is essentially about implementing something closer to "Organizations" (in GitHub terminology), scaled down to Teams. Each GitLab team has a leader who creates repositories and manages team-wide permissions.

## Key properties

* Public projects are well handled by GitHub as we all know, and there is no point in "cloning" GitHub, instead the project should have its own vision.

* Added complexity should mostly affect the internal wiring rather than UI. There is surely a way to make it look very clean and simple in the best tradition of Gitlab without sacrificing scalability.


## Model

Here is a real-world organisational model where *1p=1r* model fails to deliver. I would be surprised if we are the only ones matching this profile:

#### Actors

* We are a software development group in a non-technical enterprise.
* We have 1 **GitLab** instance behind corporate firewall. It has 1 **administrator** (superuser)
* We have 4 **teams**
* Each team has 5 **developers**.
* 1 developer in a team is a **leader**.
* We don't have guests as such (everybody who has LDAP credentials is effectively a **guest**)
* Each team runs 5-10 **projects**. Structural layout of a typical project is something like:

```
Main repository of the Product X (project tree with submodule pointers)
    Submodule repo A (some library code we cloned from github)
    Submodule repo B (our server backend code)
    Submodule repo C (our UI code)
    Child project repo D (client-specific stuff: configuration, templates, binaries, etc.)
    ...
Junk repository A
Something-we-cloned-and-forgot-about-it-next-day repository B
Repository-we-gave-to-a-intern-to-devour C
```
* Each project repository has a **maintainer**. 

* We have 30 clients within and outside enterprise. A client typically has a few focal points (**reporters**) who report bugs and request new features. A reporter is typically no CS major and couldn't care less if a software project consists of backend, UI, dependency libraries and all that kind of crap. All he cares about is to report a bug in Product X.

That's it.

#### Use cases

As an **administrator**, I want:

* create teams
* destroy teams
* do anything I want

As a **team leader**, I want:

* Put random people on a team (from an LDAP directory)
* Kick people from a team
* Create and destroy projects
* Assign reporters per project
* Assign developers per project
* Say which reporters are allowed to browse project code
* Review commits to my projects
* Review and reassign issues across my projects
* Inherit **maintainer** role in all of my project repositories
* Pass team leadership to another developer

As a project **developer**, I want:

* add project repositories. For each repo I added, I am the **maintainer**
* commit code to my projects
* modify issues assigned to my projects
* I cannot modify project-wide access control list - we have a **team leader** for that
* I could be a member of multiple teams

As a repository **maintainer**, I want to be able to:

* destroy a repository
* mark repository *private* (some cool stuff I'm want to play with)
* mark repository *read-only* (team can't push)
* share repository with the rest of the team (team can push)

As a **reporter**, I want:

* Create an issue for the project
* Review project issues
* I might be allowed to browse actual code

As a **guest**, I want:

* Browse cover pages of teams, see who team members and leaders are
* Browse cover pages of team's projects