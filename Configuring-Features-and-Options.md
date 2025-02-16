# Configuring Features and Options from a Barcode 

The _**Features & Options**_ configuration item allows you to set job requirements based on the build string or barcode. You can create a feature for each position or group of positions that identify a job element for each job type. Additionally, you can create an option for each possible value of the feature.

## Sample Features & Options Tab
 
## Identifying a Feature from a Sample Barcode
To add a heated seat mat to a job, for example, you need to know the seat location, which is left or right, and if the seat has a heater. In the following sample barcode, position 17 identifies the seat location. Using the sample barcode below, position 17 identifies the seat location and has a value of 1 for a left-hand seat and 2 for a right-hand seat. Position 24 indicates if the heater is included for the job. The value for this position can be H if the heater is needed for the job and x if not.

 
To create the job on the production line, configure a feature that looks at position 17 for the seat location and position 24 to determine of the heater is present. Next, create two options: one to define a left hand seat. One to define a right hand seat.
 to define a left hand seat anfor the feature. One option looks for a 1 in position 17 to create a left-hand seat. A second option would look for the number 2 in position 17 to create a right-hand seat. Both options would look for an H in position 24.

After you identify each feature and its options, the next step is to associate any other production elements (components, fasteners, tasks, tests, attributes, and defects needed to complete the job. You may want to create these elements before you create the jobs. Working with the plant engineering team, you can identify the features associated with each barcode or build string position, their values, and the requirements for each feature and option.

Step-by-step directions for creating, editing, and deleting features and options follow.

## Creating a Feature

To create a new feature:
<ol>
<li>	Double-click in the **Features & Options** tab and click **New Feature** in the drop-down menu. The Editing Options of Feature window is displayed. [View?](javascript:TextPopup(this))</li>
<li>Complete the Feature group box.</li>
<ol>
    <li>Enter a name for the feature in the local language. Be sure to include the seat side in the name (e.g., LH-Back Assembly, RH-Back Assembly)</li>
   <li> Select the job type for which this feature is used from the Job Type drop-down list. If a feature is used on multiple job types, you should create a separate feature for each job type.</li>
 > Note: You must assign a job type to a feature to save the configuration. An error is generated if you try to save a configuration that has a feature without a job type assigned.

    <li>Select the Enabled check box.</li>
* Enter a description for the feature in English if English is not used in the Name field.
* Enter the starting barcode position for which you are creating the feature. If the feature uses only one barcode position, enter that position here.
* Enter a selection mask if the more than one non-consecutive barcode position is needed to identify a feature.
>In the example above, the barcode positions are not consecutive so you need a selection mask to signal which barcode positions to read. The selection mask for this example would be OxxxxxxxO, where the first O represents the position specified in the Position in Barcode field. the progtam begins reading the barcode at position 16, skips the next seven positions and reads position 24.
- If only one barcode position is needed, leave this field blank.
- If multiple barcode positions are used but are consecutive, leave this field blank.
1. Create the first option for the feature.
* Click Create in the Options group box. The Creating a New Option group box is enabled.
* Enter an option code. The option code is the concatenated values of the possible combinations resulting from the mask being applied over the build string. They are values that would have to be matched when the barcode is scanned. Continuing with the heated seat mat example, you would create an option code of 1H.
    * Enter a name for the option. You may want to use a value that describes the option. You can also use the option code.
    * Enter a description, if applicable.
    * Enter a display name to display if the Name is too long.  
    *	Select a part number from the drop-down list.
Parts are  maintained in the Part Numbers configuration item.  The part number selected here is passed to the Binning and Checkpoint operations and the 
Job Status Monitor
Generic Device if a part number attribute is not assigned.
</ol>
  
1. Add the requirements needed to complete the option by clicking a requirements tab and selecting the necessary items.
 
1. Add any component, fastener, task, and test requirements for the option

- Click the tab to display possible requirements.
- Select the check box for each requirement for the option.
1. Add any attribute requirements.
 - Click the Attribute tab to list all attributes.  
 - Select the check box for a required attribute.
1. iii.	Select the attribute item from the drop-down list in the Item field. Its value is displayed.
1. iv.	Repeat the previous two steps for each required attribute.
1. c.	Add any defect requirements.
    1. i.	Click the Defect tab to list all defects.  
    1. ii.	Select the check box for the applicable defect layouts to include from the available options. If you don't select any layouts, all possible layouts for the feature job type will be available.
    1. iii.	Select the check box for the applicable attribute locations. Defects for the locations are displayed.
    1. iv.	Select the check box for each required defect.
1. Note: Right-click in the tab to display a drop-down menu with options to check or uncheck all defects.
1. Note: Be sure to create supporting operations for the requirements. A scan job is necessary to identify a component, for example. A fastening operation is needed to attach fasteners to a component. Inspection operations are needed to identify defects.
1. 5.	Click Save. The option is added to the Options list box.
1. 6.	Click OK in the bottom of the window to save the feature.

## Cloning Options 
When adding multiple options to a feature, you can create new options using the steps listed above. You can also clone the option. Cloning an option duplicates all information associated with the option, including any selections from the requirement tabs. You may want to clone an option if only minor changes are needed. If an option has many differences, it may be quicker to create the option from scratch.
To clone an option:
1.	Right-click the option in the Options list box.
2.	Click the Clone Option button. [View?](javascript:TextPopup(this))
The Cloning An Option window is displayed. [View?](javascript:TextPopup(this))
3.	Complete the window and click OK. The cloned option is displayed in the Options list box.
4.	Make changes to the cloned option as necessary.
5.	Click Save to save the cloned option.
6.	Click OK to save the changes to the feature.

### Editing an Option 

To edit an option:
<ol>
1. Click the option in the Options list box. Fields associated with the selected option are displayed in the right panel. View?_Insert an image here._
1. Click the **Edit** button at the bottom of the Options list box. The Editing an Existing Option group box is enabled in the right panel.
1. Update the fields as necessary.
1. Update the requirements as necessary. To remove a requirement, clear its check box.
1. Click **Save** to save the option changes.
1. Click **OK** to save the changes to the feature.
</ol>

### Deleting an Option 

To delete an option:

1. Click the option in the Options list box and click **Delete**. A confirmation dialog box is displayed. [View?](javascript:TextPopup(this))
1. Click **OK** to delete the option from the feature.
1. Click **OK** to save the changes to the feature.

## Cloning a Feature

Creating features and options in the configuration file can be a time-consuming process. Often you need to create multiple, similar features. You can clone an entire feature when applicable to speed up the process. You can then make needed changes rather than starting from scratch.

To clone a feature:

1. Click the feature in the __**Features & Options**__ tab. The drop-down menu is displayed.
1. Click **Clone Feature**. [View?](javascript:TextPopup(this)). A copy of the selected feature is added to the Features and Options tab with the name _**Copy of <feature name>**_.
1. Edit the feature and its options as needed using the directions above.



