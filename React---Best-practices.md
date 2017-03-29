##### 1.

```
import React from 'react';

class App extends React.Component {
   render() {
      return <div>{this.props.children}</div>;
   }
}

App.propTypes = {
   children: React.propTypes.node
};
```

```
import React, { Component, PropTypes } from 'react';

class App extents Component {
   render() {
      return <div>{this.props.children}</div>;
   }
}

App.propTypes = {
   children: PropTypes.node
};
```

##### 2.

```
Button.propTypes = {
   label: PropTypes.oneOfType([PropTypes.string, PropTypes.node])
};
```
```
EventList.propType = {
   events: PropTypes.arrayOf(PropTypes.shape({
      id: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
      detail: PropTypes.shape({
         name: PropTypes.string,
         location: PropTypes.string
      })
   }))
};
```

##### 3.

```
function Button(props) {
   return (
      <button
         onClick={props.onClick}
         disabled={props.disabled}
         className={`${styles.btn} ${props.primary ? styles.primary : styles.ghost}`}
      >
         {props.label}
      </button>
   );
}
```

```
const Button = props => {
   const { label, onClick, disabled, primary } = props;
   return (
      <button
         onClick={onClick}
         disabled={disabled}
         className={`${styles.btn} ${primary ? styles.primary : styles.ghost}`}
      >
         {label}
      </button>
   );
}
```

##### 4.
```
handleStepChange(change) {
   this.setState({
      currentStep: this.state.currentStep + change
   });
}
```

```
_handleStepChange = change => {
   const { currentStep } = this.state;

   this.setState({
      currentStep: currentStep + change
   });
}
```
