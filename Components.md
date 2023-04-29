# Components


## Toast notifications 

The toast notification system for this project is triggered using a redux slice. To use the notification system:

1. Bring in the hook `useDistaptch()` from react-redux and the function `setToast()` from the toast slice
2. Use the dispatch object to call `setToast()`, passing it an object with the notification message, alert type (used for the colour of notification that will be displayed) and isOpen (passing true opens the toast panel). The function should look something link this: 
 
```js
dispatch(
	setToast({ message: "good morning!", alertType: "info", isOpen: true }),
);
```

For details on the different alert types see the options available for Alert components in the [MaterialUI documentation](https://mui.com/material-ui/react-snackbar/).