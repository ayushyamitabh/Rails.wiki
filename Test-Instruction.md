# Rule:
- For all the test files, the filename should be in this format: name.test.jsx
- Run npm test to run the tests

# Main Tool
- Jest: It is a common testing tool for Javascript
- https://jestjs.io/docs/en/getting-started.html

# Snapshot
- Prequirement: 
     Import renderer from 'react-test-renderer';
     Import {page} from "page location";
- For UI Testing
- The way snapshot testing works: it will creates a snapshot file when the test cases run for the first time. It takes a “snapshot” or a saved state of the code. Later when the test cases are running again, Jest will compare the snapshot file to the objects and classes to determine whether the test cases will pass or not.
- Format: renderer.create(<page / (>) props=".."(if page had) ).toJSON().toMatchSnapshot();

# Enzyme
- Enzyme provide different type of renders which help us to have better unitTest, since they have different methods to access nodes of the page tree. Therefore, the test becomes narrowed. 
- Prequirement:
     Install: npm i --save-dev enzyme (the package) <br />
              npm i --save-dev enzyme-adapter-react-16 (adapter between react and enzyme)<br />
     Improt: Import {shallow, configure, render, mount} from 'Enzyme'<br />
             Import Aapter from 'enzyme-adapter-react-16' <br />
     configure({ adapter: new Adapter() }) <br />
- Information: shallow, render and mount is the different type of renders. <br />
               Shallow is one level deep of code, it makes the component as unit, therefore the test will not be asserted on the behavior of the children component. <br />
               Mount: return the whole DOM <br />
               Render: calls render function but only render children component. <br />
- There are a lot of methods https://airbnb.io/enzyme/docs/api <br />
--Note: use toBe(true), Jest, instead of any checking statements the example of link displays.
- A exmaple: Exists Method <br />
-- format: it('should have a class name called Header', () => { expect(shallow(<DashboardHeader />).exists('.Header')).toBe(true)}); <br/>
if the page DashboardHeader contains the className Header, test passed.


     