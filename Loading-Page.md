The Loading Page component is a mostly empty screen with the [CGLoadingSpinner](https://github.com/blchelle/collabogreat/wiki/CGLoadingSpinner-Component) placed in the middle.

## Usage
The Loading page is used entirely as a loading animation for page loads. Thus, the most common way to use this component is to put it as the fallback prop in a Suspense component

### Example Usage
***
```javascript
<Suspense fallback={<Loading />}>
    <Route exact path='/dashboard' component={Dashboard} />
    <Route exact path='/loading' component={Loading} />
</Suspense>
```

