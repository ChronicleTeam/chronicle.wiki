TODO: Rémi

# Implementation Details

## Code Structure

### Backend

### Frontend
```
/
|- static/ # staticly served files
|- src/ # source code
|  |- lib/ # utility code
|  |  |- api/ # api-related code
|  |  |- components/ # reusable Svelte components
|  |  |- types/ # TypeScript type definitions
|  |
|  |- routes/ # web routes
|  |  |- login/ # login page
|  |  |- logout/ # logout page
|  |  |- register/ # register page
|  |  |- (authGuarded)/ # pages that require authentication
|  |  |  |- tables/ # the data management page
|  |  |  |- dashboards/ # the dashboard/canvas management page
|  |  |
|  |  |- +page.svelte # home page
|  |  |- +layout.svelte # shared page layout
|  |
|  |- app.html,app.css,app.d.ts # Top-level Svelte app
|
|- ... # config files
```



## Key Features & Modules

