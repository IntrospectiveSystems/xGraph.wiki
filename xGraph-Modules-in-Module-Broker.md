## Module List
### 2DView
2DView adds and renders a Pixi.js stage on the div provided by the Viewify class. Currently, only Pixi primitives can be added to the scene/rendered. 

### 3DView
The 3DView Module adds and renders a [three.js scene](https://threejs.org/docs/index.html#api/scenes/Scene) on the div 
provided by the Viewify class (referenced in `this.Vlt.div`). Currently only three.js primitives 
and generated [three.js Object3D](https://threejs.org/docs/index.html#api/core/Object3D) models 
can be added to the scene and rendered. 

### AceEditorView
The AceEditorView entity is the Apex and only entity of the AceEditorView Module. This entity requres its Setup function invoked during the Setup phase of Nexus startup. 

### BankAccount
This module, together with the BankAccount and BankPatron systems, is an example of how an xGraph system can work with another system. The BankAccount module acts as an account, with the ability to check the balance of the account, deposit to the account, or withdrawal from the account, by acting on the "Check Balance, "Deposit", and "Withdraw" commands.

### BankPatron
This module, together with the BankAccount and BankPatron systems, is an example of how an xGraph system can work with another system. The BankPatron module acts as a command line user interface, prompting the user to make a selection, and then sending that command to the BankAccount system. 

### FlatFile
FlatFile creates a FlatFile database using JSON format. By default data is saved in local working directory as Database.db. Records are simply overwritten on new Put commands. 

### HelloWorld
This is the HelloWorld Module. This module is an example of how multiple entities that communicate inside a module. 

### MenuBar
Menubar takes only one Parameter, optionally: Buttons. Without the Parameter, nothing will break, however, nothing will be shown in the bar. 

### Mouse
The Mouse entity is the Apex and only entity of the Mouse Module.
The main capability of this entity is to add a mouse (&keydown) listener to the canvas that is provided when the SetDomElement command is called. Currently MouseEnter, MouseLeave, Wheel, LeftMouseDown, RightMouseDown, LeftMouseUp, RightMouseUp, and KeyDown events are captured.

### NeDB
This module is a wrapper for the npm package [NeDB](https://github.com/louischatriot/nedb).

### PanelView
The Most Basic Panel Requires no Pars. By default it will fill the space proveided by its parent, split it in half veritcally (one panel on the left, one on the right), and place its first two children inside the panels. 

### Perceptron
The main capability of this entity is to initialize and work with a neataptic.js perceptron network. 

### Ping
This is the Ping module. This module works with the Pong module as an example of how multiple modules (Ping and Pong) communicate inside a system.

### Plexus
Plexus is a dynamic router that routes connections, and assigns the port to servers requesting publication. Plexus registers a server with a channel name and host, and assigns that server a port. Plexus handles connection requests by channel name. 

### Pong
This is the Pong module. This module works with the Ping module as an example of how multiple modules (Ping and Pong) communicate inside a system. 

### Popup
View is the only required Parameter, and is a Module Address. It will define the Module to generate and show inside the popup. 

### Proxy
Proxy is a core module used to create TCP socket connections between two modules in different systems. Proxy can operate as either a Server linked to a specific Module within the same system, or as a Client connected to another Proxy or other TCP connection. Then, modules can send commands to the Proxy as if it were the destination module.
Proxy may also use the Plexus module to route message between modules instead of directly linking to other Proxy modules. In this case set Par.Chan on Proxy in a Proxy pair (Clients, Server). Proxy will need a local Plexus server running. See the Examples in Examples/MultipleSystemsWithPlexus

### RootView
A RootView is the most basic root container view, and is the starting point for most view layouts. That is, it is the most basic view that can attach itself to the DOM.
RootView builds and renders a page by reading and building the view modules specified in the "Layout" parameter. RootView only works with view modules, or any module who's Apex entity is a Viewify subclass.

### ServerProxy
The ServerProxy Entity is the Apex and only Entity of the ServerProxy Module.
This Module should be deployed server-side and is used to communicate with Modules on the browser.

### SQLite
SQLite is an adapter that allows xGraph to communicate with SQLite databases. SQLite wraps the Sqlite3 node.js module.

### TableView
TableView is a module for creating a sortable HTML Table.
To show data, the TableView needs at least 2 Pars, Source and Columns.
Source is the module that TableView will send GetData to, to obtain the data that will go in the rows.

### Validate
Validate is a module that runs tests on other modules. The tests for a module are described in a test.json file, which should be included with each module. Validate generates the module being tested, and then perform the tests that are laid out it the test.json file. 

### WebProxy
The WebProxy Entity is the Apex and only Entity of the WebProxy Module.
This Module should be deployed browser-side and is used to communicate with Modules on a system running in a server side arrangement.

### WebViewer
WebViewer starts up an http server and, on connection, a web server for interfacing a browser-side xGraph System to another xGraph System. Communication between these two systems is done by the ServerProxy module (server side) and the WebProxy on the browser. Both of these modules interface with WebViewer programmatically. 