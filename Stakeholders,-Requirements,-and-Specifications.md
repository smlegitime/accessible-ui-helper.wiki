# Stakeholders
* Application users (Web, Mobile)
* Developers
* General users for “in-situ”/situational accessibility (for example: reducing the number of taps required on a smartphone screen for a navigation app that a user may take on a road trip)
* Disabled users
 * Visually impaired
 * Colorblind
 * Flash sensitive
 * People unable to use a mouse
 * Deaf people


# Requirements
### User Story
As a web developer, I want a tool that takes in a URL
* Calls that page and displays it
* Retrieves the HTML elements of the rendered page 
* Runs a scan on the page to check for the presence of W3C rules compliance
* A default scan and a custom scan (manual)
* A “render accessible” feature that displays the mock of the “fixed” page with accessibility features included
* The mock is returned with basic HTML, CSS, and Vanilla JavaScript
* A default rendering (baseline fix) and a custom rendering, where the rendered page can be 
* * Saved 
* * Shared/Exported
so that my web page can be accessible to as many people as possible.

# Initial Specifications (Main Commands)
Through Accessible UI Helper, we aim to assist web developers in improving the quality of their pages by providing increased visual, motor, and hearing accessibility for their users.
Given a web page as input – specifically, the HTML markup for that page – our solution will have four main components (commands):
1. Scan
* The tool will evaluate the markup of the HTML page for adherence to the W3C guidelines through the following categories:
  * Keyboard compatibility
  * Availability/quality of video captions
  * Contrast
  * Clear layout and design
  * Text-to-speech
  * Large links, buttons, and controls
  * Customizable Text
  * Speech recognition
  * Understandable Content
  * Notifications and feedback
* The scan will flag issues in the webpage based on their lack of compliance with the (entire set, or subset) of categories above. Format of the scan results will be:
  * A list, OR
  * The web page, with bounding boxes around the areas of interest
* For each flagged requirement, the scan results will include a reference in the W3C web page to the corresponding guideline
2. Render
* Based on the scan outputs, the user will be able to render a version of their webpage that satisfies the guidelines. The render command will have two modes
  * A default mode, which renders the page with the fixes directly resulting from the output of the scan
  * A custom mode, which allows the user to specify which 
* Recommending color changes: HSL coloring → can keep hue but change brightness/saturation/contrast
3. Save（optional）
* The state of the scanned or rendered page could be saved through
  * Session cookies
  * Persistent cookies
* _Q: how long should the user’s history last?_
4. Export/Share
* The scan report will be saved as:
  * PDF OR
  * An HTML, CSS and JavaScript project folder
* The rendered fix will be saved as:
  * An HTML, CSS and JavaScript project folder
* The scan reports will be shared as:
  * Github issues
**Question: Shouldn’t the user experience be iterative? (i.e. Where the user can build on scanning and rendering until they are satisfied with the page and can export).**
