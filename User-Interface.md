The interface for Minder is intended to be minimal, putting the focus on the content itself. The main window is comprised of three main components:

* [[The header bar|Header Bar]]
* The mind-map canvas
* The sidebar

### Header Bar

The header bar runs across the top of the main window. It provides quick access to several functions. Simply click on one of the buttons in the header bar to access its functionality.

INSERT IMAGE

TBD

### Mind-Map Canvas

This is the main area below the header bar where the user can create, edit, view and rearrange mind map nodes.

INSERT IMAGE

TBD

#### Canvas Contextual Menu

By right-clicking anywhere in the canvas, you can bring up a contextual menu that provides an extensive list of functionality to use within the canvas.

INSERT IMAGE

The following table summarizes each option in this menu.

| Option | Keyboard Shortcut | Description |
|--------|-------------------|-------------|
| Copy | Control-C | Copies the currently selected node and its descendants. |
| Cut | Control-X | Copies the currently selected node and its descendants and deletes them from the canvas. |
| Paste | Control-V | Copies previously copied node tree as a child of the currently selected node. |
| Delete | Delete | Removes the currently selected node and its descendants from the canvas. |
| Edit... | E | Displays the currently selected node within the sidebar which allows all of the node information to be changed. |
| Add Task | | This item will be displayed if the currently selected node is not already a task. Selecting this option will make the current node a task and will cause all parent nodes to display node tasks under them. |
| Remove Task | | This item will be displayed if the currently selected node is already a task. Selecting this option will remove the task identifier from the current node and adjust all parent nodes accordingly. |
| Add Note | | Displays the node note field in the sidebar, giving it immediate input focus. |
| Add Image | | This item is displayed if the currently selected node does not have an image associated with it. Displays an open file dialog to allow you to select any image from the file system to associate with the currently selected node. |
| Remove Image | | This item is displayed if the currently selected node already has an image associated with it. Selecting this option will remove the image from the current node. |
| Fold Children | F | This item is displayed if the currently selected node does not have its descendant nodes folded. Selecting this option will hide the descendant nodes of the currently selected node from view, replacing them with a small rectangular box with two dots in it. |
| Unfold Children | F | This item is displayed if the currently selected node already has its descendant nodes folded. Selecting this option will redisplay the descendant nodes of the current node. |
| Add Root Node |  | Adds a new root node to the canvas and allows the node text to be immediately edited. |
| Add Child Node | Tab | Adds a new node as a child of the currently selected node, making the node text immediately editable. |
| Add Sibling Node | Return | Adds a new node as a sibling of the currently selected node, making the node text immediately editable. |
| Select Node / Root | M | Selects the root node of the current node. If no node is currently selected, the root node of the first tree will be selected. |
| Select Node / Next Sibling | N | Selects the next sibling node of the current node. |
| Select Node / Previous Sibling | P | Selects the previous sibling node of the current node. |
| Select Node / First Child | C | Selects the first child node of the current node. |
| Select Node / Parent | A | Selects the parent node of te current node. |
| Center Current Node | Shift-C | Causes the mind-map to be panned such that the current node is centered within the canvas for better focus. |
| Detach | | Detaches the current node and its descendants from its parent node, making current node a root node of its own tree. |

### Sidebar

The sidebar displays and exposes additional functionality about the currently selected node or the mind-map itself. It is comprised of two tabbed panels:  Node and Map.  By default, the sidebar is not displayed, allowing the canvas to be front and center. To display or hide the sidebar, click on the right-most header bar button.

INSERT IMAGE

#### Node Properties Panel

To view functionality and information about the currently selected node, select the **Node** tab at the top of the sidebar. This will allow you to quickly change any of the node properties for the currently selected node as well as access quick functions for the current node. All changes made in this panel will be immediately and automatically saved to the current document.

INSERT IMAGE

The _Title_ field allows the text that is displayed in the node in the canvas to be changed. To edit, simply select text or insert the cursor at the desired location and type.

The _Task_ toggle will cause the task functionality for the current node to be enabled or disabled. If a node is enabled as a task, the canvas will display a small circle to the left of the node text which can be clicked on using the mouse to indicate that the task has been completed or not. Hovering the mouse over a task circle will display the task completion percent for the given node.

The _Fold_ toggle will cause all of the descendant nodes of the current node to be shown or hidden from view. If nodes are hidden from view, a small rectangle with two dots will be displayed to the right of the node to indicate that nodes are folded. To unfold a node within the canvas, simply click on the fold rectangle using the mouse to bring those nodes back into view.

The _Link Color_ button displays the current color associated with the node and its parent-attached link. To change this color, click on the button. This will display a color chooser window. Simply select a color from this window and click the **Select** button to change the color.

The _Note_ text field allows the user to attach additional textual information to the node. If this field contains text, a special icon will be displayed to the right of the node text in the canvas. If this field is empty, the node icon in the canvas will be removed. You can display the note associated with the node as a tooltip by hovering the mouse pointer over a note icon.

The _Image_ area will either display a button to click on to add an image to the current node (if one doesn't currently exist) or it will display the current image as a thumbnail. To add an image, simply click on the **Add Image...** button which will display a standard file chooser. Choosing a file and clicking on the "Select" button will display the image in the sidebar and add an image to the node within the canvas. If the mouse cursor is hovering over the image thumbnail, two buttons will be overlayed on the image. The left button that looks like a pencil, if clicked, will allow the image to be edited in the image editor. The right button that looks like a trash can, if clicked, will remove the image from the current node, updating the canvas as well. To associate a different image with a node, you can either remove it using the trash can icon, click on the edit button and change the image within the image editor, or you can drag and drop an image onto the current image to change it.