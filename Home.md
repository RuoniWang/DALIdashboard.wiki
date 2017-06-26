Welcome to the DALIdashboard wiki!

React Dataflow:
- Top level: projects list with image and descriptions, viewable in the sidebar (sidebar is a list of links to the projects)

- Each project component is a child component, image and descriptions passed down to the child component. Upon component mounting, child component will do HTTP GET request to find members of the project and their information

- There is a members tab in the sidebar, which links to a members' page that show all the members and their pictures (hover: their message).(later might add visualizations of where they are)





