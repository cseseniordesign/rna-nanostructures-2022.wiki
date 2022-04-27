# Documentation

This wiki page compiles documentation for the RNAMake Portal Project. This information is also available in the documentation folder in the codebase.

Included in the documentation folder is 
- Selected Documentation from the Previous Team 
    - `/2020-21-docs`
- Wagtail CMS Documentation
    - `tutorials/wagtail.md`
    - `tutorials/cms_default_theme.pdf`
- Process & Requirements Documentation
    - `process/process.md`
    - `process/requirements.md`
- Code Reference
    - `reference/react-reference.md`
- User Manual
    - `user-manual.md`

The `airavata-docs` folder contains documentation for the Airavata Portal specifically.

### Contacts for Indiana

**General Communication**: Eroma Abeysinghe \<<eabeysin@iu.edu>\>

**Development**: Marcus Aaron Christie \<<machrist@iu.edu>\>

**Backend**: Dimuthu Upeksha Wannipurage \<<dwannipu@iu.ed>\>

Dinuka S De Silva \<<dinsdesi@iu.edu>\>

# Requirements

## User Interface Requirements

1.  The User-Interface (UI) shall be implemented using the Airavata Django Portal, a web interface to the Apache Airavata API.
2.  The UI shall provide a landing page.
    1.  The landing page shall provide high-level information about the RNA Nanostructures Science Gateway project.
    2.  The landing page shall provide a button to enable Users to log in to the system.
        1.  The log-in page shall enable Users to log in using their institution credentials or a registered account.
        2.  The log-in page shall be implemented using CILogon
        3.  CILogon shall be used to require a User to have a registered account.
        4.  CILogon shall be used to verify the validity of a User's credentials.
            1.  CILogon shall reject admission into the application provided invalid credentials.
            2.  CILogon shall enable admission into the application provided valid credentials.
    3.  The landing page shall provide a button to enable Users to register for an account.
        1.  Users shall be required to register with their first name.
        2.  Users shall be required to register with their last name.
        3.  Users shall be required to register with a username.
        4.  Users shall be required to register with a valid email address.
        5.  Users shall be required to register with a valid password.
3.  The User shall be redirected to the available Django Portal upon successful login.
    1.  Should a User login with a valid Administrator account, the User shall be redirected to a management portal.
        1.  The management portal shall provide manager privileges.
            1.  Manager privileges include:
                1.  Implementing new applications
                2.  Modifying existing applications
                3.  Adding additional resources to run applications
                4.  Managing user accounts
                5.  Viewing all jobs and their histories
    2.  Should a User login with a valid User account, the User shall be redirected to a user portal
        1.  The user portal shall provide Users with the ability to perform the following tasks: 
            1.  Select an application to run
            2.  View recently conducted experiments
            3.  Browse experiments
            4.  View the current state of experiments
            5.  Cancel current experiments
            6.  Create new projects
            7.  Edit existing projects
            8.  Upload new files
            9.  Manage files
            10. Download files
            11. Log out from their account
            12. Create new groups
            13. Manage existing groups
            14. Manage group settings
            15. Upload SSH keys
            16. View recent notifications
            17. Email Settings

## RNA Scaffolding Application Requirements

1.  The application shall be integrated into the UI.
    1.  The application shall be implemented using Python3.
2.  The application shall require a user to submit a PDB file.
    1.  The application shall verify the integrity of the PDB file.
        1.  The application shall verify the integrity the validity of the PDB file according to the following criteria:
            1.  Filetype ( .pdb)
            2.  Verify by content (ask Joseph about how he does it).
            3.  The PDB file shall be composed of the base pairs to build the RNA 3D scaffold from.
3.  The application shall require a User to enter the starting base pair.
    1.  The starting base pair shall be provided by the User through a text box.
4.  The application shall require a User to enter the end base pair.
    1.  The end base pair shall be provided by the User through a text box.
5. The application shall require a User to enter the number of designs.
    1.  The number of designs shall be provided by the User through a text box.
6. The application shall process the User-provided PDB file using the Design RNA Scaffold application available through RNA Make.
7. The application shall return the a PDB file provided by the Design RNA Scaffold application.
    1.  The returned PDB file shall be downloadable by the User.
    2.  The PDB shall be rendered using JSMol.
        1.  The rendering shall be embedded within the application.
        2.  The rendering shall be viewable in "cartoon" mode.
        3.  The new scaffold built from RNAMake will be highlighted.
8. The application shall return a CSV file provided by the Design RNA Scaffold Application.
    1.  The CSV file shall be displayed in the form of a table.
        1.  The table shall be embedded within the application.

## Airavata Extension Requirements

1.  The Airavata API shall be extended to support job scheduling through HTCondor.
2.  The Airavata API shall be extended to  enable users to submit jobs on the Open Science Grid.
3.  The Airavata API shall be extended to incorporate a Groovy template for HTCondor.
4.  The Airavata API shall be extended to include an HTCondor command map.


## Django Extension Requirements

1.  Be able to send an email to the User.
    1.  The email shall be sent to the email address associated with their account.
    2.  The Django Extension shall be able to send Job Completion emails.
        1.  Job Completion emails shall include the following information:
            1.  Job title
            2.  Associated application
            3.  Time of competition
            4.  Job run time
    3.  The Django Extension shall be able to send Error emails.
        1.  Error emails shall include the following information:
            1.  Job title
            2.  Associated application
            3.  Time of error
            4.  Error messages
2.  The Django Extension shall integrate the API extensions provided by the Airavata Extension as discussed within the Airavata Extension Requirements.

# Process Documentation

The process documentation will include (release by release)

- Plans for development
- Completed action items
- Changing requirements

## Overall Development plan

### Release 1

#### Tasks Completed

1. Development environments are setup
2. Basic wireframes are completed
3. User stories are added to Zenhub

### Release 2: React frontend skeleton live demo

#### Overview

1. Figma Mockup of Website
2. Demoable ReactJS Implementation of Mockup

#### Tasks Completed

1. Figma Mockup-Development
2. Team HCC Accounts Created and Verified
3. Researched Javascript and ReactJS
4. React Project Pages Created and Implemented
    1. Landing Page
    2. Workspace
    3. Job Submission
    4. Past Experiments
    5. About, Contact
    6. Documentation
    7. Groups
    8. File Upload

#### Risks & Roadblocks

1. Development may be delayed due to time needed to move Airavata Django Portal to ReactJS from previous team’s code base
    1. Team will invest time in researching code base to resolve any issues now instead of later
2. Ran into issues with code base
    1. Met and agreed on a standard format for file structure
3. Running out of time for this release
    1. Learning process for team
    2. Team members volunteered outside of team time to complete this release
4. Backloaded Sprints

### Release 3

#### Overview

1. React Front End is attached to Django Backend
    1. No Functionality
    2. Switch from VueJS to ReactJS
    3. Fine Tune Front End
2. Job Submission and Job Submission Results
    1. Job Submission page is created and functional
    2. User can choose which settings to apply to the job
    3. Job Submission Results can be viewed

#### Tasks Completed

1. Agreed on Project Vision: *To create a working web portal that is aesthetically pleasing and easy to use that contains a login page, guided RNA structure creation with options, an RNA structure creation summary, and a molecular viewer that shows a 3D rendering of the structure*
2. Adjusted Project Direction from continuous communication with sponsors and Indiana
3. Created and refined Architecture Diagram
4. Indiana provided a development gateway
    1. Front-facing page
    2. Functional login
    3. Landing page
5. Used Cookiecutter and webpack to create a custom UI plugin for the Django portal which contains our React UI
6. Minor Changes to UI
5. Revamped Project Roadmap:

> **Release 3: Django Development and Frontend Connection**
> 
> Integrate Team's React frontend (alongside refinements) with Django middleware via Cookiecutter, get the application running on Anvil for Sponsors to interact with, and provide an Architecture Diagram (before and after)
> 
> **Release 4: Working Frontend and Minimum Viable Product** 
> 
> Provide SSO login, make application function with job submission and results, and allow custom settings
> 
> **Release 5: Frontend Refinement and backend bug fixes**
> 
> Create a more user-friendly UI and polish the login
> 
> **Release 6: Bug Fixes, Final touches for presentation**

**Parking Lot**
- RNA molecule viewer
- Account Setting Functionality

#### Roadblocks

1. Unable to add any new compute resources because only Scigap admins can access the pgadmin portal
2. Indiana is on holiday, so we cannot install the Cookiecutter plugin which contains the React UI on their servers
    1. There is no convenient way to share our progress with sponsors
3. All changes seen are made on local development environments
    1. Public Website located at: https://dev.rnamake.scigap.org/
4. Once the team and Indiana is back from Holiday, work can resume on setting up the authorization

### Release 4: Minimum Viable Product

#### Overview
1. Minimum functionality for sponsors to use
2. Functional Job Submission
    1. Jobs can be submitted
    2. Status can be viewed
    3. Job Submission Results are available
3. User Settings for Jobs
    1. Remove user options for compute resources
    2. Base Pairs depending on Job Submission

#### Tasks Completed
1. Gateway front end changes in wagtail
    1. Contact and Home Page
    2. RNAMake Icon
2. Created simple tests for software components
3. Got integration and access to Jetstream and HTCondor
4. File and data persistence for job submissions
5. Submitting jobs and seeing job status
6. Pull data in recent experiments
7. Webhook for deployment
    1. Deploy without waiting for Indiana

#### Tasks Not Completed

1. Job Submission Results are available
2. Base Pairs depending on Job Submission

#### Risks & Roadblocks

1. HTCondor and Jetstream access
    1. Wait was due to external support delay and the team has access now
2. Team was sick
3. Slowdown with ReactJS/Django integration

### Release 5: Frontend Refinement and Backend Bug Fixes

#### Overview

1. Implementing job submission features
2. Documentation

#### Tasks Completed

1. Job Submission
    1. Return pdb files from job submission
    2. Past experiments
    3. Recent experiments
    4. Information/Tutorial on job submission
    5. Default to TTR
    6. Remove confusing/unnecessary options for job submission
2. Documentation
3. Frontend improvements
    1. Refactored the “Recent Experiments” column
    2. Also changed Icon from DNA to RNA
    3. Fixed issues with ReactJS plugin not scaling correctly
    4. Removed left sidebar
    5. Refactored job summary page to be more user friendly
    6. FAQ and Info Page
        1. Added Link to FAQ on job submission page
    7. Updated Contacts Page
4. Implemented different job presets
    1. Can select from TTR and TTR MC
5. Fixed issues with ReactJS app routing and default page
6. Fixed issue with ReactJS plugin breaking on reload
7. Fixed “RNAMake” routing to the wrong page
8. Dynamic switching for API requests when on different environments (online portal, localhost, 127.0.01)
9. Fixed Travis CI
10. Job time and memory limits increased
11. Configure HTCondor to flock to Glidei

#### Roadblocks

1. Not enough time at the end to add indicator for when a file is uploaded.
2. Ran out of time to implement the search/filter functionality for this release
3. Spring break moved around our sprint schedule, but we were able to adapt and make our schedule fit

### Release 6: Bug Fixes & Final touches

#### Overview

1. Prepare for handoff
2. Fix any remaining bugs
3. Error handling
4. Compile and organize documentation
5. Complete FAQ and Documentation pages
6. Make small improvements to the UI

#### Tasks Completed

1. Talked with Indiana about hanging jobs
    1. Allocation was the issue, not the software
2. Bug Fixes
3. Transition Document
4. Frontend refinements
    1. Job Status
    2. Job Summary page refactor
    3. FAQ page fleshed out
5. Page responsiveness enhanced
6. Added file upload indicator

#### Roadblocks

## Outstanding Requirements & Bugs

### Job Submission

* Input error indicator for users
* Cloud upload (see FileUpload.jsx Page)

### Past Experiments Page

* Refactor to be more aesthetically pleasing
* Add search functionality

### Job Summary

* Default Scores Table

### Misc.

* Molecule Viewer
* User Account Settings

The remaining tasks can be seen in ZenHub

# Wagtail CMS Documentation

Documentation for how to use Wagtail as a developer and how to edit the current website

## General Usage

In order to access Wagtail, log in to the Django Airavata portal and navigate back to the homepage using the logo in the top left corner of your screen.
Once you are on the homepage, you should see the Wagtail logo (a wagtail bird) in the bottom righthand corner.
Click on that logo and click **Go to Wagtail admin** to load the CMS.

The page that pops up will show your most recent edits (if any) and you can navigate directly to those by clicking **Edit** under any of them.
Also on that welcome page is a detailing of all the elements on the webpage including the number of pages, images, and documents.

To navigate to the pages, click the link that says **Pages** with a number above it.
This will bring you to a page listing all the child pages of "Home."
To add another page, click **+ ADD CHILD PAGE** below "Home."
To edit a current page, click on either the name of the page or the edit button below.

### Editing Elements

When you are editing a page, you have a few options for structuring the webpage.

First, the title of the page is what will be shown in the Navbar and on the tab.

Next, you need to add a row. This will generate a flex container and a bootstrap row for your content.
You can choose two types of containers: full width and max width.
I can't tell the difference between the two, but I would choose full width container to be consistent.
This container can have a background image but the styling is difficult to manage, so be prepared if you want one.

For row content, you have the following choices

#### Element Choices

---

##### Paragraph Block

A basic paragraph with a WYSIWYG editor. Can include `h1` through `h6` and almost all types of text styling.

##### Embed Block

Allows you to embed a Youtube video (and I'm guessing other embed linked items)

##### Bootstrap Jumbotron

Card for featured content. See [Bootstrap documentation](https://getbootstrap.com/docs/4.0/components/jumbotron/) for more

##### Bootstrap Button

Self-explanatory, a button. See [Bootstrap documentation](https://getbootstrap.com/docs/4.0/components/buttons/) for more

##### Bootstrap Carousel

Slideshow of content, usually images. See [Bootstrap documentation](https://getbootstrap.com/docs/4.0/components/carousel/) for more

##### Horizantal Rule

Horizantal line across page, color customized

##### Placeholder Block

Block where you can only add classes. Good for extra margins or CSS-only elements

##### IU University Block

Don't use this, it's Indiana University's footer

##### Expandable Rich Text Block

Button that toggles a paragraph block

##### Code Snippet

Add a code snippet like ``` print("Hello, World!") ``` in almost any language for display. (Does not run code)

##### Image Block

An Image. Corresponds to the `<img>` tag in HTML

##### Heading Block

`h1` to `h6` with no other text

##### Bootstrap Alert

Stylized alert. See [Bootstrap documentation](https://getbootstrap.com/docs/4.0/components/alerts/) for more

##### Bootstrap Card

Stylized card. See [Bootstrap documentation](https://getbootstrap.com/docs/4.0/components/card/) for more

##### Bootstrap Well

Stylized card, but visually seems to sink into the page instead of pop out. See [Bootstrap documentation](https://getbootstrap.com/docs/4.0/migration/#panels-thumbnails-and-wells) for more

##### Bootstrap Media Object

Heading and paragraph text with media such as an image prepended. See [Bootstrap documentation](https://getbootstrap.com/docs/4.0/components/media-object/) for more

##### Font Awesome Icon Block

An icon from the font awesome library

##### Bootstrap Embed Video

Like Embed Block but with Bootstrap stylization. See [Bootstrap documentation](https://getbootstrap.com/docs/4.0/components/embeds/) for more

##### HTML Code

Pure HTML. For when you want to bypass the automatically generated blocks.
Wagtail will not code-check these blocks, so make sure nothing crashes the webpage.

---

Once you add a block, fill out the necessary information.
The majority of them will give you a space that says *Custom Class*.
Enter a specific and unique name for the class and you should be able to apply custom CSS later.
Wagtail uses Bootstrap, so you can also use Bootstrap classes for my customization. Each element is in a row, so you can use Bootstrap Column classes for organization.


### Editing CSS

To edit the custom CSS of the webpage, click the hamburger menu and navigate to *Snippets*.
Next, click on *Custom CSS* and then click on the link *Custom Css* that pops up.
**Do not** add a new custom CSS file as that is a pain to delete and will not actually affect the CSS of the page.

To add more CSS, either edit the relevant section denoted by the comments, or add a comment header and css block.
You will reference the classes you entered while editing the elements.

_Note_, when you save the CSS, it will automatically apply to the whole website.
There are no drafts, so be careful.
If you are applying a risky change, be sure to save the previous code.

## Current Website

### Home Page

**Purpose**: The purpose of the home page is to quickly introduce new users to 
* The purpose of the RNAMake Toolkit
* Links to pages describing relevant information in more detail
* The overall aesthetic of the program
It needs to be eye-catching, but not overwhelming

#### CSS

To Edit CSS, see the __Edit CSS__ section above. The CSS for the documentation page is under the CSS Comment `--- Home Page ---` and contains the following classes currently: `home-heading`, `home-heading-text`, `home-heading-img`, `page-preview-wrapper`, `top-margin-big`, `home-heading-container`, `preview-col`

**`contact-header`**: class is used for the home page heading. It currently aligns the text in the center.

**`home-heading-text`**: class is used for the main text box on the home page. Right now it just colors the heading text.

**`home-heading-img`**: class is used for centering the RNA picture within its Bootstrap column. 

**`page-preview-wrapper`**: class is used for positioning the container for "page previews" which are the hexagonal links to other pages.

**`top-margin-big`**: class is used for creating a large top margin to maintain adequate spacing. It can be used anywhere in the project.

**`home-heading-container`**: class is a container for the top portion of the page and is used for positioning the background image. It changes the opacity of the background at <600px

**`preview-col`**: class is used for further positioning of the "page previews"

#### HTML

To edit HTML, see the __Editing Elements__ section above. This section will detail any possibly confusing sections of design.

The Home page utilizes some custom HTML blocks in order to maintain positioning and flexibility. These are used to add surrounding `div`s (containers) to elements. There will be pairs of blocks surrounding the elements with the first containing one or more divs like follows:
```HTML
<div class="classes">
```
and the second will have the exact same number of closing tags as follows
```HTML
</div>
```
or it will also contain a new opening tag which will be closed in a subsequent blocl
```HTML
</div>
<div class="classes">
```

### Contacts Page

**Purpose**: The purpose of the contacts page is to introduce the maintainers of the project as well as the developers. It needs to provide the users with points of contact in case something goes wrong or in case they want more information.

#### CSS

To Edit CSS, see the __Edit CSS__ section above. The CSS for the documentation page is under the CSS Comment `--- Home Page ---` and contains the following classes currently: `contact-header`, `contact-heading-block`, `contact-container`, `contact-card-caption`, `caption-container`, `team-contact-container`, `team-contact-img`

The purposes of these classes is commented directly in the CSS.

#### HTML

To edit HTML, see the __Editing Elements__ section above. This section will detail any possibly confusing sections of design.

The Contacts page utilizes some custom HTML blocks as containers. For more information, see the __Home page__ section.

### Documentation Page

**Purpose**: The purpose of the documentation page is to provide users with any open-source information regarding the project. This could be repositories, access to the console app, or information on how to use the application.

#### CSS

To Edit CSS, see the __Edit CSS__ section above. The CSS for the documentation page is under the CSS Comment `--- Documentation Page ---` and contains two classes currently: `doc-header` and `doc-section`.

**`doc-header`**: class used for the header of the documentation page. It currently centers the header and adds 50px of space below the header.

**`doc-section`**: class used for each individual section of documentation. This class should be used for all future sections as well to maintain styling. It currently adds 20px of space below the element.

#### HTML

To edit HTML, see the __Editing Elements__ section above. This section will detail any possibly confusing sections of design.

Each Paragraph section can be duplicated and formatting will be preserved. Just ensure the classes `doc-section col-6` are the same in each new section. `col-6` is a bootstrap class that uses half the page (6/12 units of the page to be exact). If you would like to use a different proportion of the page, you can replace the number `6` with another number out of 12 to have the unit take up that proportion of space. Make sure any group of elements have column numbers adding up to 12 or else formatting will be wrong. if you would like to have one element on a line but have it take up less than 12 units of space, add a blank element and have  it cover the remaining columns.

### About Page

**Purpose**: The purpose of the about page is to provide users with non-tutorial information about the project such as funding sources, lab information, news stories, or related papers/conference presentations.

## Wagtail CMS Default Theme

[cms_default_theme.pdf](https://github.com/cseseniordesign/rna-nanostructures/files/8565704/cms_default_theme.pdf)

# React Reference

This documentation will overview the files and the functions contained within. It will also give instructions on how to code certain functionalities. For questions regarding the backend, see the 2020-2021 documentation or contact previous teams.

## Resources

The following is a list of resources used to develop the React frontend

* [Stack Overflow](https://stackoverflow.com/)
* [React Documentation](https://reactjs.org/docs/getting-started.html)
* [Material UI Documentation](https://mui.com/material-ui/)
* [Material UI API Documentation](https://mui.com/material-ui/api/)
* [React Tutorials](https://reactjs.org/tutorial/tutorial.html)

## Main Files

Files contained just within `/src`

### App.js, App.css

`App.js` is the main static page for the React App. It holds the navigation which loads certain pages into the main display. It also defines the Effect.

The `useEffect` hook (imported from `'react'`) performs side effects on react components. Our effects script is found in `airavata-api.js`.

The major component of `App.js` is the Router (imported from `'react-router-dom'`). It takes the Navigation component (defined in `components/Navigation.jsx`) and a Switch component to load different pages. 

The router works, generically, like follows

```js
<Router>
    <Navigation />
    <Switch>
        <Route path="/page-name" exact component={() => <PageComponentName />} />
    </Switch>
</Router>
```

Where `page-name` is the name of the page you would like to route to when clicking on the respective navigation component and `PageComponentName` is the name of the JSX file where the page component is defined. The Navigation component must be updated when the routing is updated. The page must also be added to `index.js`.

### index.js, index.css

The index page is where the app is loaded. Here you can see that the app is rendered in strict mode. This allows potential problems to be highlight and does not render any visible UI. It instead activates checks and warnings. See more in the (documentation)[https://reactjs.org/docs/strict-mode.html]

Pages are also exported in this file. 

The following exports a generic page

```js
export { default as PageComponentName } from './components/PageComponentName';
```

Where `PageComponentName` denotes the name of the JSX file.

The CSS file currently contains nothing.

### airavata-api.js

The Airavata API (beautified in `documentation/beautified-airavata-api.js`) controls the effects of the App. 

### reportWebVitals.js

This script allows us to test performance.

```js
// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
```

### setupTests.js

```js
// jest-dom adds custom jest matchers for asserting on DOM nodes.
// allows you to do things like:
// expect(element).toHaveTextContent(/react/i)
// learn more: https://github.com/testing-library/jest-dom
```

## Pages

React pages are all JSX pages which look similar to HTML but have the full power of javascript (with exceptions related to page updates within React). Props are accessed through the notation `{element}`.

### FileUpload.jsx

This page creates a File Uploads table as the name predicts. It is not currently functional nor is it included in the visible pages. If a future developer would like to implement this page, the skeleton should be helpful.

#### `SearchTable()`

The function `SearchTable` returns a searchable table component. Included are the functions `createData`,`fitsSearch` described below. It also contains the variables `search`, `rows`, and `handleSearch`.

It returns a JSX table formatted with Material Paper Design. The table contains a search cell:

```js
<label htmlFor="search">
    Search Files: &nbsp; &nbsp; 
    <input type="text" id="search" onChange={() => handleSearch} />
</label>
```

and an upload cell:

```js
<label htmlFor="search">
    Upload Files: &nbsp; &nbsp; 
    <input type="file" id="file" multiple/>
</label>
```

And the table rows are automatically filtered by how they match the search via

```js
{rows.filter(fitsSearch).map((row) => (
    <TableRow
    key={row.name}
    sx={{ '&:last-child td, &:last-child th': { border: 0 } }}
    >
    <TableCell>{row.filename}</TableCell>
    <TableCell align="right">{row.user}</TableCell>
    <TableCell align="right">{row.uploadTime}</TableCell>
    <TableCell align="right"><a href="..\graphics\helix.svg">Download</a></TableCell> {/* Will be actual file from cloud */}
    </TableRow>
))}
```

##### `createData(filename, user, uploadTime)`

This function returns a structure containing the parameters to create a row in the table

##### `fitsSearch(val)`

This function returns a boolean denoting whether or not a given value contains the search criteria

##### `search`

This string variable contains the search criteria

##### `rows `

This list variable contains the rows, created by `createData` for the search table.

##### `handleSearch`

This event handler updates the search variable as the search criteria changes.

##### `FileUpload()`

The `FileUpload` function returns the search table in addition to the full page formatting

### JobName.jsx

This page returns a React Fragment containing information for a given job. It contains the following fields: name, description, design count, scaffold count, and the time limit in minutes. 

It uses multiple Material components

#### Typography

Demos:
- [Breadcrumbs](https://mui.com/components/breadcrumbs/)
- [Typography](https://mui.com/components/typography/)

API:

- [Typography API](https://mui.com/api/typography/)

(from API documentation)

#### TextField

The `TextField` is a convenience wrapper for the most common cases (80%).
It cannot be all things to all people, otherwise the API would grow out of control.

**Advanced Configuration**

It's important to understand that the text field is a simple abstraction
on top of the following components:

*   [FormControl](https://mui.com/api/form-control/)
*   [InputLabel](https://mui.com/api/input-label/)
*   [FilledInput](https://mui.com/api/filled-input/)
*   [OutlinedInput](https://mui.com/api/outlined-input/)
*   [Input](https://mui.com/api/input/)
*   [FormHelperText](https://mui.com/api/form-helper-text/)

If you wish to alter the props applied to the `input` element, you can do so as follows:

```jsx
const inputProps = {
  step: 300,
};

return <TextField id="time" type="time" inputProps={inputProps} />;
```

For advanced cases, please look at the source of TextField by clicking on the
"Edit this page" button above. Consider either:

*   using the upper case props for passing values directly to the components
*   using the underlying components directly as shown in the demos

Demos:

- [Autocomplete](https://mui.com/components/autocomplete/)
- [Pickers](https://mui.com/components/pickers/)
- [Text Fields](https://mui.com/components/text-fields/)

API:

- [TextField API](https://mui.com/api/text-field/)
- inherits [FormControl API](https://mui.com/api/form-control/)


(from API documentation)


#### Grid

Demos:

- [Grid](https://mui.com/components/grid/)

API:

- [Grid API](https://mui.com/api/grid/)

(from API documentation)

### New Experiment.jsx

This page allows the user to create and submit a new experiment.

#### Steps

```JS
const steps = ['Description', 'Settings', 'Review'];

function getStepContent(step, handleChange, state, handleUpload, fileState) {
  switch (step) {
    case 0:
      return <JobName handleChange={handleChange} state={state}/>;
    case 1:
      return <PDBSettings handleChange={handleChange} state={state} handleUpload={handleUpload} fileState = {fileState}/>;
    case 2:
      return <Review settings={state}/>;
    default:
      throw new Error('Unknown step');
  }
}
```
These steps are the three sections of information that need to be filled out: Submission Description

#### submitExperiment()

This asynchronous function takes one parameter (`info`). It constructs the actual experiment and submits the input through the Airavata API and to the correct compute resources.

### Past Experiments.jsx

This page allows users to view the experiments they have run in the past. It is mostly static information, but loads the experiments though the asyncronous `loadExperiments()` function. 

#### loadExperiments()

```JS
const data = await window.AiravataAPI.services.ExperimentSearchService.list({
    limit: 10,
    [window.AiravataAPI.models.ExperimentSearchFields.USER_NAME.name]:
        window.AiravataAPI.session.Session.username });
return data;
```

Queries the stored experiments associated with the username of the user