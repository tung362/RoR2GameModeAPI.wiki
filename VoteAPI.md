This module implements a voting system to multiplayer and single player lobbies.  
Handles registrations of custom vote polls, headers, selections, and choices  

The module should be treated like a `static class` and should be accessed accordingly `VoteAPI.PropertyFieldOrMethod`.  
Do all registrations right when your mod is added or you might run into problems  

### Vote poll:  
Vote polls is a masked container for storing the results of your votes after leaving the lobby scene.  

**How do I register a new custom vote poll?**  
```cs
VoteAPI.AddVotePoll("MyVotePoll");
```

**How do I access and check a custom vote poll result?**  
After leaving the lobby scene the API stores the results in `VoteAPI.VoteResults` and can be accessed by typing in your poll's name as the index.  
To check if a specific vote choice was chosen from the poll you use `HasVote(choiceIndex)` `choiceIndex` is the index representing your vote choice (from 1-32).  
A easy place to do all this is by using the built-in hook `GameModeAPI.OnPreGameStart += OnPreGameStart` from [GameModeAPI](https://github.com/tung362/RoR2GameModeAPI/wiki/GameModeAPI).
```cs
static void OnPreGameStart()
{
    //Access our custom vote poll that we registered
    VoteAPI.VoteResult pollResults = VoteAPI.VoteResults["MyVotePoll"];

    //Check if our specific vote choice was chosen from the poll results
    if (pollResults.Vote.HasVote(choiceIndex))
    {
        //The vote choice was chosen
    }
    else
    {
        //The vote choice was not chosen
    }
}
```

### Vote header:  
Vote header is the category header.  
![alt text](https://i.imgur.com/BMIl13D.png)  
**How do I register a new custom vote header?**  
```cs
//Creates and registers a custom vote header
RuleCategoryDef myHeader = VoteAPI.AddVoteHeader("My header name", new Color(1.0f, 0.0f, 0.0f, 1.0f), false);
```
You then use the returned header for vote selection registration.  

### Vote selection:  
Vote selection is the choice selector from a group of choices.  
![alt text](https://i.imgur.com/5lihjnU.png)  
**How do I register a new custom vote selection?**  
```cs
//Defines for the vote selection's first choice, can be condensed by using the constructor instead
ChoiceMenu myFirstChoice = new ChoiceMenu
{
    TooltipName = "My first choice name", //Choice title and name, ensure your choice name is always unique locally to the selection it belongs to
    TooltipNameColor = new Color(0.0f, 0.58f, 1.0f, 0.4f), //Choice title background color
    TooltipBody = "My choice description", //Choice description
    TooltipBodyColor = Color.black, //Choice description background color
    IconPath = "@MyAssetBundle:Assets/Resources/UI/MySprite.png", //Choice sprite icon path, can be left null if no assets are available
    ChoiceIndex = 1, //Index representing the choice, ensure it is unique locally to the vote poll it belongs to (1-32, or -1 to represent off if its a toggle)
    VotePollKey = "MyVotePoll", //The vote poll this choice belongs to
    ExtraData = null //Extra information to include should this choice be chosen by the vote selection it belongs to
};

//Creates and registers a custom vote selection
RuleDef mySelection = VoteAPI.AddVoteSelection(myHeader, "My selection name", myFirstChoice); //Ensure your selection name is always unique

//Set the default choice
mySelection.defaultChoiceIndex = 0; //Since myFirstChoice is the first choice to be added so it's index is 0
```
You then use the returned selection for vote choice registration.  

### Vote choice:  
Vote choice is one of the candidates that the vote selection could choose.  
![alt text](https://i.imgur.com/CxxELsA.png)  
**How do I register a new custom vote choice?**  
```cs
//Defines for the vote selection's second choice, can be condensed by using the constructor instead
ChoiceMenu mySecondChoice = new ChoiceMenu
{
    TooltipName = "My second choice name", //Choice title and name, ensure your choice name is always unique locally to the selection it belongs to
    TooltipNameColor = new Color(0.0f, 0.58f, 1.0f, 0.4f), //Choice title background color
    TooltipBody = "My choice description", //Choice description
    TooltipBodyColor = Color.black, //Choice description background color
    IconPath = "@MyAssetBundle:Assets/Resources/UI/MySprite.png", //Choice sprite icon path, can be left null if no assets are available
    ChoiceIndex = 2, //Index representing the choice, ensure it is unique locally to the vote poll it belongs to (1-32, or -1 to represent off if its a toggle)
    VotePollKey = "MyVotePoll", //The vote poll this choice belongs to
    ExtraData = null //Extra information to include should this choice be chosen by the vote selection it belongs to
};

//Creates and registers a custom vote choice
VoteAPI.AddVoteChoice(mySelection, mySecondChoice);
```