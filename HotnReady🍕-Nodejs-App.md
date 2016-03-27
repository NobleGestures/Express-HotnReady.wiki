![](<a href="http://tinypic.com?ref=2dgn9xh" target="_blank"><img src="http://i65.tinypic.com/2dgn9xh.png" border="0" alt="Image and video hosting by TinyPic"></a>)

![]([IMG]http://i65.tinypic.com/2dgn9xh.png[/IMG])

![](http://i65.tinypic.com/2dgn9xh.png)

## This is a express server with a simple configuration. 

**The Recipe:**

* Node 
* Express 
* Jade 
* Socketio 
* Mongoose 
* Nodemon 

**Demo Here** : 


**///////////////5 easy steps to running your server via CLI with 4 terminals**

//App Home  
   ` cd app`

//New Terminal 
    `mongodb --smallfiles`
    
//New Terminal 
    `mongo use mmdatabase`
    
//New Terminal 
    `nodemon`

// launched app instance
    

**///////////////Helpful Commands**


    //View database into mongo collections
	//New Terminal 
        mongo 
        show dbs

	//Insert data into mongo collections
	//New Terminal 
        mongo use mmdatabase
	    db.modelflows.insert({title: 'We are HotnReady!'})
	    
	//View collections
	//New Terminal 
        mongo use mmdatabase
        show collections
        db.modelflows.find().pretty()
	
	//verify or Kill mongod processes
	    ps ax | grep mongod
    	pkill -9 mongod
    	
    //If port 8080 in use 
	    ps ax | grep nodemon
	    kill -9 Portnumber
