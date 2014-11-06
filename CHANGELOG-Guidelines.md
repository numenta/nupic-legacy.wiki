A CHANGELOG is a file that sits along with the source code that defines the major changes that occur within a project's releases. Here is a sample:

```
# Changelog

## 0.1.23 (in progress)

* Style updates
* Added milestone due_on.

## 0.1.22

* Updated to client-side rendering of road map.
* Sprinter version bump to get better caching.

## 0.1.21

* Style changes for road map, removed logs.

## 0.1.20

* Using repo type to filter which repos are used in road map.
```

New lines are added to the top of the CHANGELOG. The current version being worked upon is the top entry, and as developers add features and fix bugs, we must enforce that they add entries to the CHANGELOG under the currently-developed version for important changes. 