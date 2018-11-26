# Rule:
- For all the test files, the filename should be in this format: name.test.jsx
- Run npm test to run the tests

# Main Tool
- Jest: It is a common testing tool for Javascript
- https://jestjs.io/docs/en/getting-started.html

# Snapshot
- Requirement: 
     Import renderer from 'react-test-renderer';
     Import {page} from "page location";
- For UI Testing
- The way snapshot testing works: it will create a snapshot file when the test cases run for the first time. It takes a “snapshot” or a saved state of the code. Later when the test cases are running again, Jest will compare the snapshot file to the objects and classes to determine whether the test cases will pass or not.
- Format: renderer.create(<page / (>) props=".."(if page had) ).toJSON().toMatchSnapshot();

# Enzyme
- Enzyme provides the different type of renders which help us to have better unitTest since they have different methods to access nodes of the page tree. Therefore, the test becomes narrowed. 
- Requirement:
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
- If you don't know where to begin, begin with debug method, where it rendered the page and you can console.log it and to see the difference between mount and shallow.
- A exmaple: Exists Method <br />
-- format: it('should have a class name called Header', () => { expect(shallow(<DashboardHeader />).exists('.Header')).toBe(true)}); <br/>
if the page DashboardHeader contains the className Header, test passed. This seems not useful, but when it combine with find method, it can check the class for individual class.

# Router Test
- This test verifies the path(link) and the component
- Requirement: Mount from Enzyme (since we need the whole DOM) <br />
              import { MemoryRouter } from 'react-router'; <br />
              Mock BrowserRouter, it conflicts with MemoryRouter, by creating a (__)Mock(__) folder (automated detected by Jest), creates a react-router-dom (where the BrowserRouter coming from), and set the BrowserRouter to other things such as a div. Then export it.
- MemoryRouter is a router for remembering the history. <br />
- Format:  <br />
it('/ path should redirect to Home', () => {
    const wrapper = mount(
      <MemoryRouter initialEntries={['/']}(>)
        <App /(>)
      </MemoryRouter(>)
    );
    expect(wrapper.find(Home)).toHaveLength(1);
    expect(wrapper.find(NotFound)).toHaveLength(0);
  });
- Explaination: We mount with MemoryRouter since MemoryRouter had a props called initialEntries, it customs the initial path. The find method return the node that based on the arugment. The toHaveLength check the amount of stuff, which in ths case it considers as true(1) and false(0)