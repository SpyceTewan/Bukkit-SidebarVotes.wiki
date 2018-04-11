The plugin also acts as a library, that you can import into your own plugins and use its functions. <br>
I have designed it to make it very easy to create Vote Applications

**What is a vote application?** <br>
It is my way of saying vote type or something like that. It defines what the vote will do when it passes or fails.


**Note:** You need to know how basic Bukkit plugin development works to do this. <br>
**Note:** I will be using **Eclipse Oxygen** with **craftbukkit-1.8.8-R0.1** for this tutorial! <br>
**Note:** Look at the example addon [here](https://github.com/SpyceTewan/Bukkit-SidebarVotes/tree/master/Source%20Code) if you find that easier. The code is well documented and explains everything. This wiki is a step-by-step tutorial! <br>

## Theory:
A vote application is a class that extends VoteApplication. You coding will happen in this class.
The class will then need to be registered in the VoteManager via VoteManager.register() (Static method)
My plugin will do the rest for you!

## First steps:
We will now want to make a vote application with the name diamond, that will give the player that started the vote a free diamond and if it fails, it will just message the player with "Sorry :( Better luck next time!"

**Let's go**

First you want to implement the SidebarVotes.jar library into your Bukkit plugin.

Create the class VoteDiamond and let it extend VoteApplication
```java
package at.tewan.plugins.vote.addon;

import at.tewan.plugins.vote.VoteApplication;

public class VoteDiamond extends VoteApplication{

}
```

Now add the constructor (Eclipse will auto generate it if you want)

```java
public class VoteDiamond extends VoteApplication{

	public VoteDiamond(String name, String description, String info) {
		super(name, description, info);
	}

}
```

Now you want to remove the parameters in the constructor but leave the super() and put in your name, description and info
```java
public class VoteDiamond extends VoteApplication{

	public VoteDiamond() {
		super("Diamonds", "Drop free diamonds!", "/vote-create diamonds !! :D");
	}

}
```

**There are 3 event methods. **onCreated(String[] args)** onAccepted()** and **onFailed()**<br>

```java
public class VoteDiamond extends VoteApplication{

	@Override
	public boolean onCreated(String[] args) {
		return true;
	}

	@Override
	public void onAccepted() {

	}
	
	@Override
	public void onFailed() {

	}
	
}
```

Here is the explaination of those 3 methods:
### onCreated(String[] args)
Is being called, when someone tries so start this vote. The arguments are the command arguments, so if you would type /vote-create diamonds 5, the 5 would be the first String in the args array.
The onCreated() method is being called, before the vote goes live. That means, that you can evaluate the arguments and use them as parameters for your vote. I will be using the first argument to tell, how many diamonds to drop and change the description to show the number. 

*return true*: Vote gets live!<br>
*return false* Vote gets cancelled and the voting player will get the info message sent to them.

### onAccepted()
Is being called, if the vote passes. The function of your vote application will be in here!

### onFailed()
Is being called, if the vote fails. It doesn't have any common practical use but is there, just in case.


Let's now add code to **onAccepted()** to give the voting player (From now on being called origin) one diamond and send the message *Sorry :( Better luck next time!* if it fails!

```java
public class VoteDiamond extends VoteApplication{

	...

	@SuppressWarnings("deprecation") // Deprication is here because of updateInventory()
	@Override
	public void onAccepted() {
		getOrigin().getInventory().addItem(new ItemStack(Material.DIAMOND, 1));
		getOrigin().updateInventory();
	}
	
	@Override
	public void onFailed() {
		getOrigin().sendMessage("Sorry :( Better luck next time!");
	}
	
}
```

This is our code. The last thing we need to do, is to register our VoteApplication in the VoteManager.

*Addon Plugin Main Class*
```java
package at.tewan.plugins.vote.addon;

import org.bukkit.plugin.java.JavaPlugin;

import at.tewan.plugins.vote.managers.VoteManager;

public class Main extends JavaPlugin {
	
	@Override
	public void onEnable() {
		VoteManager.register(new VoteDiamond()); // <== Passing a new object is okay because it will be cleared anyways!
	}
}

```

Let's export and test!

You can see, that we now have *Diamonds* as a voting option
![](http://tewan.diem.cl/webspace/sidebarvotesgithub/1.png)

As you can see, I can start the vote when typing /vote-create diamonds!
![](http://tewan.diem.cl/webspace/sidebarvotesgithub/2.png)

When the vote passes, I get my diamond!
![](http://tewan.diem.cl/webspace/sidebarvotesgithub/3.png)

Here I denied the vote with /vote-deny and I got the message
![](http://tewan.diem.cl/webspace/sidebarvotesgithub/4.png)

We're done! Those are the basics of making an addon for SidbarVotes!
The library has many more functions, see the sidebar for documenation on further features!