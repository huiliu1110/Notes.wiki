```
Redux is a predictable state container for JavaScript apps.

It helps you write applications that 
 - behave consistently, 
 - run in different environments(client, server, and native), 
 - and are easy to test.
 
On top of that, it provides a great developer experience, 
such as live code editing combined with a time traveling debugger[redux-devtools]. 
```
`predictable(可预测)`
```
Motivation

As the requirements for JavaScript single-page applications have become increasingly complicated,
our code must manage more state than ever before. This state can include 
 - server responses 
 - and cached data
 - as well as locally created data that has not yet been persisted to the server. 
UI state is also increasing in complexity, as we need to 
 - manage active routes, 
 - selected tabs,
 - spinners,
 - pagination controls, and so on.
  
Managing this ever-changing state is hard, 
if a model can update another model, then a view can update a model, which updates another model, and this, in turn, might cause another view to update.
At some point, you no longer understand what happens in your app as you have lost control over the when, why, and how of its state.
When a system is opaque and non-deterministic, it's hard to reproduce bugs or add new features.

As if this wasn't bad enough, consider the new requirements becoming common in front-end product development. 
As developers, we are expected to 
 - handle optimistic updates, 
 - server-side rendering, 
 - fetching data before performing route transitions, and so on. 
We find ourselves trying to manage a complexity that we have never had to deal with before, and we inevitably ask the question: is it time to give up? The answer is no. 

This complexity is difficult to handle as we're mixing two concepts that are very hard for the human mind to reason about: 
 - mutation
 - and asynchronicity.
I call them Mentos and Coke. Both can be great in separation, but together they create a mess.
Libraries like React attempt to solve this problem in the view layer by removing both asynchrony and direct DOM manipulation. However, managing the state of your data is left up to you. This is where Redux enters. 

Following in the steps of Flux, CQRS and Event Sourcing, Redux attempts to make state mutations predictable by imposing certain restrictions on how and when updates can happen. These restrictions are reflected in the three principles of Redux.
```

`persisted(被同步)` `opaque(不透明)` `non-deterministic(非确定性)` `optimistic(乐观的，理解为实时的)` `inevitably(必将)`
`asynchronicity(异步) ` `impose(强加)` `restrictions(限制)`

```
Core Concepts
Imagine your app's state is described as a plain object. For example, the state of a todo app might look like this:
{
  todos: [{
    text: 'Eat food',
    completed: true
  }, {
    text: 'Exercise',
    completed: false
  }],
  visibilityFilter: 'SHOW_COMPLETED'
}

This object is like a "model" except that there are no setters. 
This is so that different parts of the code can't change the state arbitrarily, causing hard-to-reproduce bugs.

To change something in the state, you need to dispatch an action, An action is a plain JavaScript object(notice how we don't introduce any magic?) that describes what happened. Here are a few example actions: 
{ type: 'ADD_TODO', text: 'Go to swimming pool' }
{ type: 'TOGGLE_TODO', index: 1}
{ type: 'SET_VISIBILITY_FILTER', filter: 'SHOW_ALL' }

Enforcing that every change is described as an action lets us have a clear understanding of what's going on in the app. If something changed, we know why it changed. Actions are like breadcrumbs of what has happened. 
Finally, to tie state and actions together, we write a function called a reducer. Again, nothing magical about it - it's just a function that takes state and action as arguments, and returns the next state of the app. It would be hard to write such a function for a big app, so we write smaller functions managing parts of the state:

function visibilityFilter(state = 'SHOW_ALL', action) {
  if (action.type === 'SET_VISIBILITY_FILTER') {
    return action.filter
  } else {
    return state
  }
}

function todos(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return state.concat([{ text: action.text, completed: false }])
    case 'TOGGLE_TODO':
      return state.map(
        (todo, index) => 
          action.index === index
            ? { text: todo.text, completed: !todo.completed }
            : todo
      )
    default:
      return state
  }
}

And we write another reducer that manages the complete state of our app by calling those two reducers for the corresponding state keys:

function todoApp(state = {}, action) {
  return {
    todos: todos(state.todos, action),
    visibilityFilter: visibilityFilter(state.visibilityFilter, action)
  }
}

This is basically the whole idea of Redux. Note that we haven't used any Redux APIs. It comes with a few utilities to facilitate this pattern, but the main idea is that you describe how your state is updated over time in response to action objects, and 90% of the code you write is just plain JavaScript, with no use of Redux itself, its APIs, or any magic. 
```

`arbitrarily(任意地)` `tie(绑)` `utilities(公用事业)` `facilitate(促进)`

```
Three Principles
Redux can be described in three fundamental principles:

* Single source of truth
The state of your whole application is stored in an object tree within a single store.
This makes it easy to create universal apps, as the state from your server can be serialized and hydrated into the client with no extra coding effort. A single state tree also makes it easier to debug or inspect an application; it also enables you to persist your app's state in development, for a faster development cycle. Some functionality which has been traditionally difficult to implement - Undo/Redo, for example -can suddenly become trivial to implement, if all of your state is stored in a single tree. 

console.log(store.getState())
/* Prints
{
  visibilityFilter: 'SHOW_ALL',
  todos: [
    {
      text: 'Consider using Redux',
      completed: true,
    },
    {
      text: 'Keep all state in a single tree',
      completed: false
    }
  ]
}
*/

* State is read-only
The only way to change the state is to emit an action, an object describing what happened. 
This ensures that neither the views nor the network callbacks will ever write directly to the state. Instead, they express an intent to transform the state. Because all changes are centralized and happen one by one in a strict order, there are no subtle race conditions to watch out for. As actions are just plain objects, they can be logged, serialized, stored, and later replayed for debugging or testing purposes.
store.dispatch({
  type: 'COMPLETE_TODO',
  index: 1
})

store.dispatch({
  type: 'SET_VISIBILITY_FILTER',
  filter: 'SHOW_COMPLETED'
})

* Changes are made with pure functions
To specify how the state tree is transformed by actions, you write pure reducers.
Reducers are just pure functions that take the previous state and an action, and return the next state. 
Remember to return new state objects, instead of mutating the previous state. You can start with a single reducer,
and as your app grows, split it off into smaller reducers that manage specific parts of the state tree. Because reducers are just functions, you can control the order in which they are called, pass additional data, or even make reusable reducers for common tasks such as pagination.

function visibilityFilter(state = 'SHOW_ALL', action) {
  switch(action.type) {
    case 'SET_VISIBILITY_FILTER':
      return action.filter
    default: 
      return state
  }
}

function todos(state = [], action) {
  switch(action.type) {
    case 'ADD_TODO':
      return [
        ...state,
        {
          text: action.text,
          completed: false
        }
      ]
    case 'COMPLETE_TODO':
      return state.map((todo, index) => {
        if(index === action.index) {
          return Object.assign({}, todo, {
            completed: true
          })
        }
        return todo
      })
    default:
      return state
  }
}

import { combineReducers, createStore } from 'redux'
const reducer = combineReducers({ visibilityFilter, todos })
const store = createStore(reducer)
```

`universal(普遍)` `hydrated` `persist` `trivial` `emit` `subtle`

```
Actions

Actions are payloads of information that send data from your application to your store.
They are the only source of information for the store. 
You send them to the store using store.dispatch().

Here's an example action which represents adding a new todo item:
const ADD_TODO = 'ADD_TODO'
{
  type: ADD_TODO,
  text: 'Build my first Redux app'
}

Actions are plain JavaScript objects. 
Actions mush have a type property that indicates the type of action being performed. 
Types should typically be defined as string constants. 
Once your app is large enough, you may want to move them into a separate modules.
import { ADD_TODO, REMOVE_TODO } from '../actionTypes'

Other than type, the structure of an action object is really up to you. 
If you're interested, check out Flux Standard Action for recommendations on how actions could be constructed.

We'll add one more action type to describe a user ticking off a todo as completed. 
We refer to a particular todo by index because we store them in an array. 
In a real app, it is wiser to generate a unique ID every time something new is created.
{
  type: TOGGLE_TODO,
  index: 5
}
It's a good idea to pass as little data in each action as possible. 
For example, it's better to pass index than the whole todo object.
Finally, we'll add one more action type for changing the currently visible todos.
{
  type: SET_VISIBILITY_FILTER,
  filter: SHOW_COMPLETED
}

Action Creators
Action creators are exactly that - functions that create actions. 
It's easy to conflate the terms "action" and "action creator", so do your best to use the proper term.

In Redux action creators simply return an action:
function addTodo(text) {
  return {
    type: ADD_TODO,
    text
  }
}

This makes them portable and easy to test. 
In traditional Flux, action creators often trigger a dispatch when invoked, like so:
function addTodoWithDispatch(text) {
  const action = {
    type: ADD_TODO,
    text
  }
  dispatch(action)
}

In Redux this is not the case.
Instead, to actually initiate a dispatch, pass the result to the dispatch() function:
dispatch(addTodo(text))
dispatch(completeTodo(index))

Alternatively, you can create a bound action creator that automatically dispatches:
const boundAddTodo = text => dispatch(addTodo(text))
const boundCompleteTodo = index => dispatch(completeTodo(index))

Now you'll be able to call them directly:
boundAddTodo(text)
boundCompleteTodo(index)

The dispatch() function can be accessed directly from the store as store.dispatch(), 
but more likely you'll access it using a helper like react-redux's connect().
You can use bindActionCreator() to automatically bind many action creators to a dispatch() function.

Action creators can also be asynchronous and have side-effects. 
You can read about async actions in the advanced tutorial to learn how to handle AJAX responses and compose action creators into async control flow. 
Don't skip ahead to async actions until you've completed the basics tutorial, as it covers other important concepts that are prerequisite for the advanced tutorial and async actions.

Source Code
action.js
/*
 * action types
 */

export const ADD_TODO = 'ADD_TODO'
export const TOGGLE_TODO = 'TOGGLE_TODO'
export const SET_VISIBILITY_FILTER = 'SET_VISIBILITY_FILTER'

/*
 * other constants
 */

export const VisibilityFilters = {
  SHOW_ALL: 'SHOW_ALL',
  SHOW_COMPLETED: 'SHOW_COMPLETED',
  SHOW_ACTIVE: 'SHOW_ACTIVE'
}

/* 
 * action creators
 */
export function addTodo(text) {
  return { type: ADD_TODO, text }
}

export function toggleTodo(index) {
  return { type: TOGGLE_TODO, index }
}

export function setVisibilityFilter(filter) {
  return { type: SET_VISIBILITY_FILTER, filter }
}
```
`conflate(合并)` `portable` 

```
Reducers

Actions describe the fact that something happened, but don't specify how the application's state changes in response. This is the job of reducers.

Designing the State Shape
In Redux, all the application state is stored as a single object. It's a good idea to think of its shape before writing any code. What's the minimal representation of your app's state as an object?

For our todo app, we want to store two different things:
 - The currently selected visibility filter
 - The actual list of todos.

You'll often find that you need to store some data, as well as some UI state, in the state tree. This is fine, but try to keep the data separate from the UI state.
{
  visibilityFilter: 'SHOW_ALL',
  todos: [
    {
      text: 'Consider using Redux',
      completed: true,
    },
    {
      text: 'Keep all state in a single tree',
      completed: false
    }
  ]
}

In a more complex app, you're going to want different entities to reference each other. We suggest that you keep your state as normalized as possible, without any nesting. Keep every entity in an object stored with an ID as a key, and use IDs to reference it from other entities, or lists. Think of the app's state as a database. This approach is described in normalizr's documentation in detail. For example, keeping todosById: { id -> todo } and todos: array<id> inside the state would be a better idea in a real app, but we're keeping the example simple.

Handling Actions
Now that we've decided what our state object looks like, we're ready to write a reducer for it. 
The reducer is a pure function that takes the previous state and an action, and returns the next state.
(previousState, action) => newState

It's called a reducer because it's the type of function you would pass to
Array.prototype.reduce(reducer, ?initialValue). It's very important that the reducer stays pure.

Things you should never do inside a reducer:
 - Mutate its arguments
 - Perform side effects like API calls and routing transitions
 - Call non-pure functions, e.g. Date.now() or Math.random().

We'll explore how to perform side effects in the advanced walkthrough. For now, just remember that the reducer must be pure. Given the same arguments, it should calculate the next state and return it. 
No surprises. No side effects. No API calls. No mutations. Just a calculation.

With this out of the way, let's start writing our reducer by gradually teaching it to understand the actions we defined earlier.

We'll start by specifying the initial state. Redux will call our reducer with an undefined state for the first time. This is our chance to return the initial state of our app:

import { VisibilityFilters } from './actions'
const initialState = {
  visibilityFilter: VisibilityFilters.SHOW_ALL,
  todos: []
}


```