Information about our frontend application that was built in React and MantineUI.

## Contents

1. [Considerations](#considerations)
2. [Data Fetching and Optimisations](#data-fetching-and-optimisations)
3. [Containerisation](#containerisation)

## Considerations

### Research and Planning

During the planning process of our application, we spent time looking into various libraries and solutions that could simplify the development process of our various features. Some libraries we considered were [Streamlit](https://streamlit.io/), [Dash](https://dash.plotly.com/), [Tableau](https://www.tableau.com/), and [Power BI](https://www.microsoft.com/en-us/power-platform/products/power-bi/). In particular, research was done on existing components that could be used for our schedule planner design and tables that could be used to display and edit employee and event information.

For example, we considered using [Streamlit Calendar](https://github.com/im-perativa/streamlit-calendar) and [Dash Calendar](https://github.com/pip-install-python/dash-full-calendar) to implement the schedule planner. However we found the generic calendar display lacking when it came to editing and displaying schedule information for multiple employees, and allowing the user to export the week's schedule in an easy to share format. The wireframe design for the schedule planner required custom implementation to support the various operations we planned for in the planner.

Our final decision was to use ReactJS alongside [Mantine UI](https://mantine.dev/) as it provides many well-designed components that could also be customised to fit the brand colours of MFLG. It also contained charts that we could use to speed up the development of our dashboard, as well as implement a **mobile-friendly design** for our application. We also used the [Mantine React Table](https://www.mantine-react-table.com/) library to speed up the development process for the tables needed for the CRUD operations on employees and events.

### Typescript

We also used [TypeScript](https://www.typescriptlang.org/) in our codebase as it allows us to define the data used in our application as types, allowing common bugs and typos to be caught early in the development process. The introduction of typescript becomes more important as the scale and complexity of the application increases.

## Data Fetching Optimisations

Our app is a data intensive application, where several different tables of information can be required at once. For example:

- The schedule planner page requires information about schedules and employee information to support the display employee names when swapping shifts.
- The dashboard requires employee data as well as past and forecasted demand data, and various charts display derived values to support displaying information on a daily/monthly basis and grouping information by employment type/role.

As a result, implementing a normal data fetching scheme where the necessary data is fetched every time the page is loaded will lead to poor performance of our app and poor user experience, especially as the scale of the data our app works with increases.

In light of these considerations, we use a few optimisations to keep our app performant:

### Caching data across different pages

We use the [SWR](https://swr.vercel.app/) library to provide an easy way to cache the data fetched from the backend, so that we only need to fetch data once from the backend, and reuse this data across different pages. We then only have to refetch the data programmatically whenever we make changes to the data eg. editing/adding/deleting employees or events.

### Notifications and Retrying on Error

The data fetching requests sent to the backend will retry with exponential backoff should an error be thrown. Error messages will also be shown using notifications on the frontend so the user will be aware if there are any issues fetching the data, or if the request is successful.

### useMemo and useCallback

In the context of our dashboard, where the data being displayed is derived from the raw data we fetched from the database, and we expect the user interaction to consist of changing the views between monthly and daily, and viewing the expenditure chart by role/employment type, we use the `useMemo` and `useCallback` hooks to cache the derived values/functions and only run them when dependencies change. This allows us to only recompute the values when necessary, which is when the user has changed the view of the dashboard.

## Containerisation

Similar to the other services, Docker is used to deploy the frontend application. To keep the Docker image small we use a multi-stage build, which builds the React application into individual HTML, CSS and JS files which can be easily distributed. To see this for yourself, try running `npm run build` on the frontend repo, after which you can find the build output on the `dist/` directory. These static files are then served to the user using an express server. This also means that the only NodeJS library dependency we need for the deployed container is [ExpressJs](https://expressjs.com/), which allows our frontend image to be kept within a few hundred MBs.
