
## elIocNess : Configuration

This is an example of elIocNess instanciation : 

    elIocNess = new elIocNess();
    elIocNess.setExclusionRegex( 'myRe[g]?[Ee]x(clusion)' );
    elIocNess.setSingletonRegex( 'my(Singleton|DAO|Queue)Reg(ex)?' );
    elIocNess.addDirectories( ['myDirectory', 'AnotherOne', 'ALastOne'] );
    elIocNess.addAlias( 'myAlias', 'my.full.path.of.ClassName');
    elIocNess.addToCache( anObject );
    elIocNess.addConstant( 'myConstant', 'Value passed to objects with myConstant property' ); 


First, we create an elIocNess instance :  
  
    elIocNess = new elIocNess();
    
    
We configure exclusion regex for skip CFC to be loaded by IOC :  
  
    elIocNess.setExclusionRegex( 'myRe[g]?[Ee]x(clusion)' );
     
    
We configure singleton regex for determine which CFC will be loaded only one time :  
  
    elIocNess.setSingletonRegex( 'my(Singleton|DAO|Queue)Reg(ex)?' );
    
    
Then, we add directory/ies where are stored your CFCs :  
  
    elIocNess.addDirectories( ['myDirectory', 'AnotherOne', 'ALastOne'] );
    

If you want to map a specific name to a CFC :  
  
    elIocNess.addAlias( 'myAlias', 'my.full.path.of.ClassName');
    
    
If you want to add an already loaded CFC to elIocNess cache :  
  
    elIocNess.addToCache( anObject );    
    
    
If you want to add a "constant" to your object :  
  
    elIocNess.addConstant( 'myConstant', 96 );    
    
    
.