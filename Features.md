# Program
The program itself is a Windows Forms application that is written in C#. The structure of the program is loosely based on the Document/View pattern used in MFC or Borland OWL back in the day.
## Frame Window
This is the main window of the program.
* It has a menu bar with New/Open/Save/Save As/Close options.
* Menu items are enabled or disabled depending on whether an active document exists (loaded or created)
* It prompts the user to save or discard unsaved changes when the user wants to close the frame window, load another document, or close the current document.
* It prompts the user for the path of the document file when saving a new document or saving an existing document as another file.
## DataStore
This is the "document" object that stores all the data and is the only object that accesses the data storage.
* It encapsulates the data. The only way to access the data is through accessor methods and public properties.
* The underlying data storage mechanism is SQLite.
* The document object calls the prompting methods on the frame window to alert the user when unsaved changes exist or if the user needs to supply a name for a new file.
## DataStorageItem
This is a generic class that serves as a wrapper around other data classes, and adds a set of flags to indicate if the the contained object was newly added, modified, or deleted.
* Flags to indicate if a data object was added, updated, or deleted
* Properties to get and set the added, updated, and deleted flags
* An type operator overload to return the contained data item instead of the container object.
## AddUpdateDeleteSorter
Objects of this class work together with `DataStorageItem` objects to split lists of data objects into collections of objects that were added, objects that were modified, and objects that were deleted.
* This is a generic class with the same type as the type of the contained object in the `DataStorageItem` objects
* A list of `DataStorageItem` objects is passed to the constructor and the constructor sorts the list into separate lists for added, modified, deleted, and untouched objects.
* Properties exist to access the added, modified, deleted, and untouched collections individually.
