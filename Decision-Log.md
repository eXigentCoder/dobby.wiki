# Language Flavour

The considered options were
* ES6
* TypeScript
* ClojureScript

## Decision
TypeScript

## Reasoning
Given that this project might get quite large and hopefully have a few contributors TS should allow for better context and intent revealing code. Pure JS might be faster when you are just one developer the extra types should allow for a good compromise. In addition it should make generating API documentation simpler.

I would still like to do at least one example using ClojureScript as I believe it will lead to higher quality, more maintainable code, the downside being far fewer developers know it.

# Testing Library

The considered options were
* Jest
* Mocha
* Cucumber + Gherkin
* [riteway](https://www.npmjs.com/package/riteway)

Links:
* [An Overview of JavaScript Testing in 2019](https://medium.com/welldone-software/an-overview-of-javascript-testing-in-2019-264e19514d0a)
* [Rethinking Unit Test Assertions](https://medium.com/javascript-scene/rethinking-unit-test-assertions-55f59358253f)
* [Mocking is a Code Smell](https://medium.com/javascript-scene/mocking-is-a-code-smell-944a70c90a6a)

## Decision
Jest

## Reasoning
Simple, and faster as the project gets large, also popular like Mocha so lower barrier to entry than something like Cucumber.