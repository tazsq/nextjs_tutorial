-next js has file system routing
every route is represented in folders and subfolders
every folder has a layout and page file
layout file can render a page file or other layout file as children ---i dont know how to render layout inside layout
every paage file inside the subfolder of a folder containing layout file is changed on routing the layout remains same as defined in the parent folder
You can create separate UIs for each route using layout.tsx and page.tsx files.

page.tsx is a special Next.js file that exports a React component, and it's required for the route to be accessible. In your application, you already have a page file: /app/page.tsx - this is the home page associated with the route /.

To create a nested route, you can nest folders inside each other and add page.tsx files inside them
