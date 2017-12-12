## Video tutorials

You can learn more about using Phenex for phenotype annotation by viewing our [introductory screencasts](https://www.youtube.com/channel/UCEJqJ6r00D5W61tv1K4xDvA).

## Ontology  configuration
By default, Phenex comes pre-configured with the ontologies used for the Phenoscape project, but it can be configured to load terms from any OBO ontology from the web or a local file.  Configuration of ontologies in Phenex has two components:

1. adding term sources - URLs representing OBO files; and
2. specifying the set of terms which should be available within each kind of entry field - an entry field can allow terms from a subset of a given ontology, or from more than one ontology.

### Term sources
To edit the list of terms sources, open the Ontology Sources panel by selecting View > Config > Ontology Sources from the menu.  Add a new source by pressing the '+' button.  Enter an HTTP or local file URL in the URL column, and an optional label of your choice in the Label column.  Press "Apply" to save your list of ontology sources.  You will need to relaunch Phenex in order for it to download the given files and load all the terms into its ontology session.

### Entry field filters
The set of terms available in a given entry field are determined by term filters.  Term filters are just saved search specifications which can be created using the Search Panel.  To apply a term filter to a particular type of entry field, save it in one of the standard locations (below).

### Creating a term filter
Open the Search Panel from View > Ontology > Search Panel.  Configure the search to specify the needed terms - you can test the result by performing the search with the Search button.  Save the filter by pressing the disk icon.  Here is an example of a term filter used for the entity field in the Phenoscape configuration:

![Phenex entity filter example](https://wiki.phenoscape.org/wg/phenoscape/images/8/8d/Phenex_entity_filter.png)

### Configuring entry fields
To configure a particular entry field, place a filter file with the appropriate name in the Filters folder within the [Phenex settings folder](#locating-the-phenex-settings-folder). You may need to create the Filters folder. You will need to relaunch Phenex for the new filters to take effect.  The following types of entry fields are available:
* Taxa: `<Phenex settings folder>/Filters/taxa.xml`
    - Used in the Taxa panel: Valid Taxon column
* Museum collections: `<Phenex settings folder>/Filters/museums.xml`
    - Used in the Specimens panel: Collection column
* Entities: `<Phenex settings folder>/Filters/entities.xml`
    - Used in the Phenotypes panel: Entity column, Related Entity column
* Qualities: `<Phenex settings folder>/Filters/qualities.xml`
    - Used in the Phenotypes panel: Quality column
* Units: `<Phenex settings folder>/Filters/units.xml`
    - Used in the Phenotypes panel: Unit column
* Relations: `<Phenex settings folder>/Filters/relations.xml`
    - Specifies the relations available when creating post-compositions

## Locating the Phenex settings folder
The Phenex settings folder contains cached copies of downloaded ontology files, entry field filter files, and other settings files.  Its location is dependent on the platform on which you're running Phenex.
* **Mac OS X:**  `<user's home>/Library/Application Support/Phenex`
    - In Mac OS 10.7+, this folder is hidden but can be made visible by going to Finder> Go > Go to Folder, and typing in `~/Library`
* **Windows:** `C:\Documents and Settings\<user's name>\Phenex`
* **Unix:**  `<user's home>/.phenex`

## Creating, opening, and saving data files

This introductory screencast demonstrates how to create, open and save files in Phenex: <https://www.youtube.com/watch?v=4y68PehOnSo>.

Phenex uses the NeXML file format for evolutionary data.  NEXUS formatted phylogenetic matrices can be converted to NeXML format by using the NeXML plugin within Mesquite. The plugin is available from the [nexml/nexml-java repository releases](https://github.com/nexml/nexml.java/releases/tag/mesquite-nexml-v0.1), currently as v0.1. To install the plugin, follow these steps:

1. Download the archive of the plugin (ignore the source code archive unless you want to build it from source).
2. If you use the command line, unzip the archive from within the Mesquite application folder (usually created as `Mesquite_Folder`). The components of the plugin should automatically end up in the right places.
3. If you use Finder or a similar graphical file navigation tool, expand the archive (usually a double-click), and then move the _contents_ of the `mesquite/` and `org/` folders into the correspondingly named folders in the Mesquite application folder (usually created as `Mesquite_Folder`). See the following screenshots for illustration:
![NeXML plugin configuration](http://wiki.phenoscape.org/wg/phenoscape/images/2/2e/Nexml_plugin.png)

## Entering polymorphic or uncertain state values
The Phenex matrix editor can handle entry of polymorphic or uncertain state values within cells. In order to enter multiple states in a single cell,you must use the matrix "quick editor". Just beneath the matrix view, there is a checkbox titled "Use quick editor". After enabling this setting, when you click to edit a cell, instead of popping up a states menu, the cell will become an editable text field, which operates very much like the matrix cell editor in Mesquite. Here you can simply type the symbol of the state you want to enter. If you want to enter a polymorphism of states 0 and 1, simply enter "0&1" (no spaces). For an uncertainty, use a slash: "0/1".

## Consistency Review panel
Phenex includes a Consistency Review panel which reports problematic or missing annotations. The consistency issues currently evaluated are:

* Unannotated state.
* Empty _entity_ field.
* Empty _quality_ field.
* Post-composition consisting of more than one differentia (may be okay).
* Relational quality used without a _related entity_.
* _Related entity_ entered without a relational quality.
* Biological process entity not used with a process quality.
* Qualities descending from different attributes used in states for a given character.

## Collaboration via file change detection and autosave
Phenex includes two features that are intended to facilitate multiple curators editing shared files (such as in Dropbox).

* **File change detection and reload:** If a file changes on disk while it is being edited by Phenex, Phenex will detect the change and alert the user. The user will be given the opportunity to load the most current version of the file, so that conflicting edits are not produced. If the open file is in an edited, unsaved state, the unsaved edits will need to be discarded before reloading.
* **Autosave:** To make it unlikely that Phenex will be holding unsaved edits at the time a file changes via Dropbox, an autosave feature is provided that immediately writes every edit to disk. This must be enabled via the menu command `File > Enable Autosave`. Currently the setting is not persistent; it needs to be turned on each time Phenex is launched.

## Ontology Request Broker (ORB)

During the course of curation, a term may be needed which isn't available in a given ontology. Using ORB, the curator can request a provisional term from the [Bioportal provisional term service](http://www.bioontology.org/wiki/index.php/BioPortal_Provisional_Terms).

* Select `ORB > Request New Term...` and fill out the request dialog.
* A provisional term with a temporary ID and the requested name will immediately be added to the Phenex ontology session. This term will now be available within all ontology autocomplete fields in Phenex. Provisional terms are displayed in <span style="color:#800080;">purple</span> within data fields.
* If the provisional term is assigned a permanent ID via the [provisional term management interface][Ontology Request Broker] (not part of Phenex), when Phenex next loads any data file containing that term, it will auto-migrate data using the provisional ID to the permanent ID.
* See the [Ontology Request Broker] documentation for more information on the overall workflow for handling provisional terms.

[Ontology Request Broker]: https://wiki.phenoscape.org/wiki/Ontology_Request_Broker