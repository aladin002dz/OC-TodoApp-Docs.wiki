The code of the app is provided with a set of tests, built with “**Jasmine**” the testing framework built for “behavior driven development”.
	In the folder “test” there are two file:

1.“**SpecRunner.html**”: contains the interface to check the tests in a visual way, and get error messages in case some tests fail, otherwise all the dots in the summary section will look green, as in the description below:  
![Testing](./images/performance-audit.png)

![Testing](./images/performance-performance.png)

![Testing](./images/performance-network.png)
Legend:  
1: dots for each test, green for success and red for failure.  
2: suite of tests.  
3: title of a suite of tests.  
4: title of a test function.  

2.“**ControllerSpec.js**”:  contains the specification for the test, written in blocks of “describe()”, that describe a suite of tests and “it()” as an individual test specification. This is a typical sample of the code:
```javascript
describe('routing', function () {

    it('should show all entries without a route', function () {
        var todo = {title: 'my todo'};
        setUpModel([todo]);

        subject.setView('');

        expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
    });
    
});
```

