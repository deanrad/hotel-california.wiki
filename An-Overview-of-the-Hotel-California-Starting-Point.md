Before going through the Goals, it's helpful to be super-clear on where we're starting.
Feel free to refer to this page any time for contextual informations about the data architecture,
or reference information that might help you get through the Goals faster.

## Phase 1 - Clone the project

This is a way you could get a copy (clone) of the project from github, using the git command-line tool:

```
git --version
git clone https://github.com/deanius/hotel-california.git HC
cd HC
```

## Phase 2 - Get on the right branch

The project contains solution branches for each goal, but we want to be
on the branch that is made just for starting, `antares-demo-starter`.

```
git fetch
git checkout -b antares-demo-starter
git log
# One of first commits listed should be one updating `antares-protocol` to 2.9.0 or greater
```

## Phase 3 - Run the Application

We have a hybrid client/server app so we run some commands differently on account of that:

```
yarn run yarns      # npm install both server and client
yarn start          # start server and client
```
- [ ] Verify that the app runs in the browser on http://localhost:3120 upon `yarn start`.
- [ ] Verify that live reloading works on the client by changing something in `client/src/App.js`.
- [ ] Verify live reloading works on the server by deleting some of the hard-coded `initialState` in `server.js`.
- [ ] Verify that room clicks change the room's status (in that browser only)

You should be able to affect the rooms or the occupancy individually, and will have to Reload the browser to see changes (only while it is not yet real time!)

## Phase 4 - Understand the API Responses

See the rooms, returned in an object under the key `objects`.

```
curl http://localhost:8470/api/rooms
```

See the occupancies, returned as a top array.

```
curl http://localhost:8470/api/occupancy
```

These endpoints serve up responses from a hard-coded state object in the `initialState` constant of `server.js`.

- [ ] Verify you've seen the responses, through curl, Postman, the browser or another tool

## Phase 5 - Understand the Redux Actions and State

### The Store Shape

`room` - This top level key (note the lack of an 's'!) stores an array of room objects, currently with just the `num` property, but here is where additional fields about the room (eg how many beds) would be stored. It is structured this way because we tend to know the rooms all up front, and not frequently add or remove them, so having them keyed on a number is not important yet.

`occupancy` - This is an object where the keys are room `num`s, and the values are occupancy strings such as `hold`, `open` or `full`. It is keyed by room number to provide an easy way to lookup and change occupancy values for a specific room.

### Actions

`loadRooms` - Replaces the `room` array with the action's payload.

`setOccupancy` - Sets an individual room's `occupancy`, identified by the room `num` in the payload.

The UI components that need to display a room's number, and a background corresponding to the occupancy, recieve a `num` and an `occupancy`, which we call a RoomView. These are generated on the fly in a `mapStateToProps` function.

- [ ] Verify you've seen these actions in Redux DevTools, and understand what information they convey in their payloads.
- [ ] Verify you can time-travel with DevTools to see how the app's state changed as each action arrived.
- [ ] Verify you can manually dispatch an action and see the UI change.

## Phase 6 - Set up your learning plan to Get Real-Time™️

You have just completed Goal 0, verifying your local setup!

To make this app realtime, with a database, and including other cool features like playing sounds upon occupancy changes, we will modify it in stages. Each stage has a corresponding Pull Request isolating its changes.

Get an overview of the most important first changes [here](https://github.com/deanius/hotel-california/pull/10), or review the goals individually:

- [Goal 1 - Room 20 is blinking, synced across clients.](https://github.com/deanius/hotel-california/pull/3)
- [Goal 2 - Client can send holdRoom action to self, server; not yet to other clients.](https://github.com/deanius/hotel-california/pull/4)
- [Goal 3 - Occupancy changes now flow to all clients in Real-Time !](https://github.com/deanius/hotel-california/pull/5)
- [Goal 4 - The server maintains and returns a shared store of state (Redux).](https://github.com/deanius/hotel-california/pull/8)
- [Goal 5 - Use a real Mongo DB for persistence.](https://github.com/deanius/hotel-california/pull/7)
- [Goal 6 - Play a sound when room holds are placed.](https://github.com/deanius/hotel-california/pull/9)

> One never plans to fail; one fails to plan.

If you want to learn to do real-time of this application, you'll need to schedule time to go through these modules. I recommend leaving at least 30-60 minutes for each module, leaving more time if you're very junior. Those who have worked with Redux, React, and WebSockets before, and are just learning how the Antares Protocol structures their code, may be able to get by with less time.

Your timing needs may vary - but open an issue or tweet with your status, or send pull requests - if you want to help yourself stay on track. A fellow Hotel Californian, or myself will get.
