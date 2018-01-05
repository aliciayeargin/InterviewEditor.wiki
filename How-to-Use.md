## Create a new project

The first step in using the tool is to get a new file set up.

![Interview Editor - New File](https://i.imgur.com/hIjH59w.png)

Menu method: 
1. Click **File** in the top menu.
2. Click **New**.
3. Choose a location and name for the file and click **Save**.

Shortcut method: 
1. Press **CTRL + N**.
2. Choose a location and name for the file and click **Save**.

A new project with a default story beat is created. The tool requires that there be at least one beat in a project.

![Interview Editor - New File Created](https://i.imgur.com/aYUBYwa.png)

In the General section, there are five pieces of data that every story beat has, regardless of type: 
1. **ID**: This is generated automatically by the tool so that it has a way of finding specific beats.
2. **Background Image**: This is the name of the background image that should be displayed for the beat.
3. **Character Image**: This is the name of the character image that should be displayed for the beat.
4. **Beat Type**: This sets the type of story beat, either Choice or Narrative.
5. **Main Text**: This is the text that is displayed on screen for the players to see.

## Add a beat

Most conversations have multiple bits of dialog to them, unless you're Ron Swanson. For all the non-Swansons, adding new beats is the next step in using the tool.

![Interview Editor - Add Beat](https://i.imgur.com/T6tuM3d.png)

Steps: 

1. Click the '**+**' button next to the beat selection box.

A new beat is added, which the tool sets to Narrative by default.

![Interview Editor - New Beat Added](https://i.imgur.com/QVsTzOA.png)

## Change the beat type

The beat type can be easily changed at any time. 

![Interview Editor - Change Beat Type](https://i.imgur.com/hbw33xc.png)

Steps: 

1. Click the drop down box labeled **Beat Type**.
2. Select the type, either **Choice** or **Narrative**.

The UI will automatically update to enable or disable the necessary sections based off of the selected beat type.

![Interview Editor - Beat Type Changed](https://i.imgur.com/QCeRlUN.png)

## Set the next beat

The next step in creating dialog is connecting beats together so that they can flow like a conversation would.

### Narrative

For a Narrative beat, this can be done in the section labeled "Narrative".

![Interview Editor - Narrative Next Beat](https://i.imgur.com/ILZdX1X.png)

Steps: 

1. Click the drop down box labeled **Next** in the Narrative section.
2. Select the beat that you'd like to come after the currently selected beat.

The tool automatically updates the section labeled "Next" just above the narrative section, making it easy to see what the next beat is.

![Interview Editor - Narrative Next Beat Chosen](https://i.imgur.com/HRLWqGF.png)

There are multiple ways of going to the beat that's listed as the next beat:
* Going to the Selection drop down box and selecting the beat.
* Clicking the **Next** button in the Next section.
* Clicking the **Load** button in the Narrative section.
* Pressing **CTRL + '+'**.

![Interview Editor - Next Beat with Previous Beat](https://i.imgur.com/2paICna.png)

After going to the next beat, the UI updates, and the beat that just had its next beat assigned is now listed as the previous beat. (Clicking the Previous button loads that previous beat as the current beat.)

A new beat can easily be created as the current beat's next beat by simply clicking the **New** button in the Narrative section.

![Interview Editor - New Next Narrative Beat](https://i.imgur.com/Ju0wReS.png)

### Choice

For a Choice beat, the process of adding a next beat is similar. There are just three more spots than in a Narrative beat.

![Interview Editor - Next Beat for Choice Beat](https://i.imgur.com/7uk3m5C.png)

Steps: 

1. Click the drop down box labeled **Next** for one of the choices in the Choice section.
2. Select the beat that you'd like to come after the currently selected beat if the player makes that choice.

Similar to adding next beats for Narrative choices, the New button can be used to add a new beat as the next beat. There is also a New All button that will add new beats to all three choices.

![Interview Editor - All New Next Beats for Choice Beat](https://i.imgur.com/iM4CU2y.png)

***

### **Previous Section**: [Introduction](https://github.com/aliciayeargin/InterviewEditor/wiki/Introduction) | **Next Section**: [Features](https://github.com/aliciayeargin/InterviewEditor/wiki/Features)