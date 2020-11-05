# Frontend Core Principles

## Movie Structure

* In Baku, users create movies by creating shots and capturing images. They can also move those images around, copy them, remove them. All those actions are saved as "Events". A movie can be visualized as a plain JSON Object, an array of said events.

* An event always follow this structure : 
`{
  readonly action: BakuAction;
  readonly value: any;
  readonly user: string;
  readonly timestamp: Date;
}`

* All the available action are listed in this [file](https://github.com/oxymore-tech/baku/blob/55c90d8f372992d7bc0d9f01b016c2a840f9be8a/front/src/utils/types.ts#L1)

## State management

The web app state is managed via [vuex](https://vuex.vuejs.org/#what-is-a-state-management-pattern)

The store is divided in 6 parts : 
* Webrtc - Handles everything related to webrtc features (for smartphone sync)
* Project - Handles everything related to the movie (actions, movie info)
* Capture - Handles everything related to capturing shots, selecting capture device
* User - Handles everything related to the current user (nickname, history of seen project...)
* Clipboard - Handles copy actions (quite a simple state, could be moved to project store)
* Socket - Handle everything related to the websocket connectivity to the server (responsible for real time updates of movies)

***

# Backend Core Principles

## Code Structure

The back-end code is divided into a few packages:
* api - Defines the high level services (interfaces) & methods used by baku
* model - Contains all the object used by the backend
* rest - Contains all the Rest APIs end points regrouped into Controllers
* service - Defines the implementation of services from api package

## Services
* HistoryService - Contains the logic for the event based system  
* ImageService - Handles everything around images (upload, export...)
* MovieService - Handles movie generation (.mp4 creation & download)
* PermissionService - Contains the logic about permissions
* CollaborationSyncService - Handles the realtime communication between users
* IssueService - Manages the issues raises by users in the UI & bridges them to github
