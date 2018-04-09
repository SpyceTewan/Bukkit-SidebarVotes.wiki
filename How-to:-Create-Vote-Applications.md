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

**There are 3 event methods. onCreated(String[] args) onAccepted() and onFailed()**<br>
For now, we want to add all 3 of them
```java
public class VoteDiamond extends VoteApplication{

	public VoteDiamond() {
		super("Diamonds", "Drop free diamonds!", "/vote-create diamonds !! :D");
	}
	
	@Override
	public boolean onCreated(String[] args) {
		return false;
	}
	
	@Override
	public void onAccepted() {
		
	}
	
	@Override
	public void onFailed() {
		
	}
	
}
```