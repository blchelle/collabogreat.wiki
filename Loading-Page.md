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

## Mockups
The Loading Page component will same on all screen sizes with the only difference being the size of the [CGLoadingSpinner](https://github.com/blchelle/collabogreat/wiki/CGLoadingSpinner-Component)<br/><br/>
![Loading](https://user-images.githubusercontent.com/39068407/93687643-768c0d00-fa7c-11ea-9665-88078c0006d7.png)

