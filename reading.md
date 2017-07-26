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

```