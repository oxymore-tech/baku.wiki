# Frontend Core Principles

In this article, we will go over a few concepts that you need to now to help on the baku project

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