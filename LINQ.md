*LINQ*

If you're familiar with SQL (Which if I'm being honest I'm not) then you'll have a quick grasp of what *LINQ* is. *LINQ* is a query tool used for creating specific search parameters one a List data structure in C#. Using *LINQ* is a quick way to create a new sub list of the list you're searching based on multiple parameters. Lets say for example you have a player Inventory. In an inventory you can have many things, weapons, armor, consumables, junk any number of things. Now lets say you're player wants to enchant a weapon. Well using *LINQ* you can quickly create a new list to display to the player of all weapons that are able to be enchanted. Lets Look at an example from a game I made for the Global Game Jam 2018.

<pre><code>

List<Transmission> posts = new List<Transmission>(); // Creates a List of type Transmission

// bIsPostive is a variable to hold a change of opinion if the change is positive
if (bIsPostitive)
{
    posts.Clear(); // Clears the List posts
                            
// Sets posts to the sub List using a LINQ search
    posts = (from top in GameManager.instance.options.fullDeck 
             where top.topic == newTopic.topic 
             && top.transmissionType == newTopic.emoState 
             && top.changeInOpinion > 0 
             select top).ToList<Transmission>();
}
// if change of opinion is not positive
else
{
     posts.Clear(); // Clears the List posts
           
// Sets posts to the sub List using a LINQ search
     posts = (from top in GameManager.instance.options.fullDeck 
              where top.topic == newTopic.topic 
              && top.transmissionType == newTopic.emoState 
              && top.changeInOpinion < 0 
              select top).ToList<Transmission>();
}
</code></pre>

Now while many of the variables have little context here, the important things to notice are the keywords *from* *in* *where* and *select*. These are the keywords used for *LINQ*. The order when creating the search is *from* then a variable declaration. So in the example above the variable *top* is similar to a variable you would use in a foreach loop. After *from* it's the *in* keyword. This is the List you want to search. In the example about the list is called *fullDeck* and it's found in our GameManager and is part of the options variable. After you have these two pieces then it's the *where* keyword. This is your conditions list. What conditions are you looking for from the Items in the original list. In the Example about I use 3 different conditions and they are separated by the conditional and symbol *&&* you could also use the conditional or symbol *||* in your condition statement. Once your conditions are set, the final keyword is *select* and then the variable name again. The final part for this example is to put it in a new list that's where the *ToList<Transmission>()* command comes in. This will get every item from the original list, and put it in a new list.

Without using LINQ you would then have to create multiple foreach loops depending on how complicated your search is. It's a very powerful tool for searching through Lists when you want to match multiple criteria.