<img height=70px align="left" src="https://github.com/Ahsxka/MerakiNetOps/assets/162576190/f2d0f136-911b-4eb3-ab20-2355f932492e"></img>
# base.py

The base.py module offers essential utility functions used as a foundation for building configuration modules within the MerakiNetOps project.



## Functions:

1. **choose_file():**
   - Opens a file dialog window using the tkinter library, allowing the user to select a file from their local filesystem.
   - **Returns:** The path of the selected file.

2. **get_network_id(session, org_id, network_name):**
   - Retrieves the ID of a network given its name and the ID of its parent organization.
   - **Parameters:**
     - `session`: Meraki session object used for API calls.
     - `org_id`: The ID of the organization to which the network belongs.
     - `network_name`: The name of the network whose ID is to be retrieved.
   - **Returns:** The ID of the specified network.
   - **Note:** Prints an error message and returns None if the network is not found.

3. **get_organization_id(session, org_name):**
   - Retrieves the ID of an organization given its name.
   - **Parameters:**
     - `session`: Meraki session object used for API calls.
     - `org_name`: The name of the organization whose ID is to be retrieved.
   - **Returns:** The ID of the specified organization.
   - **Note:** Prints an error message and exits the script if the organization is not found.

4. **menu_builder(menu_title="Menu", options=['Option 1', 'Option 2']):**
   - Constructs an interactive menu with the provided title and options, allowing users to select one or more items.
   - **Parameters:**
     - `menu_title` (optional): Title of the menu (default is "Menu").
     - `options`: List of strings representing menu options.
   - **Returns:** A list containing the selected options.
   - **Note:** Continues to prompt the user until valid choices are made.

5. **get_option(choices, options):**
   - Helper function used by `menu_builder()` to parse user input and return the corresponding options.
   - **Parameters:**
     - `choices`: List of strings representing the user's choices.
     - `options`: List of strings representing menu options.
   - **Returns:** A list containing the selected options.

6. **get_encoding(file_path):**
   - Attempts to determine the encoding of a file by trying various encoding schemes.
   - **Parameters:**
     - `file_path`: Path to the file whose encoding needs to be determined.
   - **Returns:** The detected encoding of the file, or None if the encoding cannot be determined.