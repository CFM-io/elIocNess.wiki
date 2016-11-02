
## elIocNess : Usage

For a description of elIocNess configuration, see [[Configuration]] section.    

### Component example

First you need to create a simple CFC : 
    
    (model/myBean.cfc)   
    component accessors=true output=false {
    
        property type="model.io.daoAdapter" name="dao"; // our expected singleton object
    
        public model.myBean function init() {
            super.init();
        }
    }

(Accessors are not required, if you have a setter who's matching with the property name 'myDao' => 'setMyDao')    
    
Then another object class, we suppose that this one will be a singleton* : 
    
    (model/io/daoAdapter.cfc)    
    component accessors=true output=false {
    
        public model.myBean function init() {
            super.init();
        }
    }

When you have "finish" your model, you can load the IOC system and play with it.

    // load elIocNess and setup
    ioc = new elIocNess();
    ioc.setSingletonRegex( 'dao[a-zAZ]+' );
    ioc.addDirectory( ['/model'] );

    // starting play
    myBeanInstance = ioc.getObject('myBean');
     
    // automatically the "dao" property is populate by elIocNess
    dao = myBeanInstance.getDao();
    
    
elIocNess look **first at property type**, if type is not set it will look for a match with the property name.
Using short name of your class as the property name is not required, but is a "recommended" practice.    
       

### Constant example

You can use elIocNess to load "constant" value to your object.    
    
    (model/myBean.cfc)    
    component accessors=true output=false {
    
        property type="model.io.daoAdapter" name="dao";
        property type="string" name="RestServerAddress";  // our constant
    
        public model.myBean function init() {
            super.init();
        }
    }

You just need to add your constant in your class and setup with elIocNess

    // load elIocNess and setup
    ioc = new elIocNess();
    ioc.setSingletonRegex( 'dao[a-zAZ]+' );
    ioc.addDirectory( ['/model'] );
    ioc.addConstant( 'RestServerAddress', 'http://myserverAddress.url/api/rest/' );

    // starting play
    myBeanInstance = ioc.getObject('myBean');
     
    // automatically your object has the value setted
    url = myBeanInstance.getRestServerAddress();



\* a singleton is an object which will be (or should be) loaded only once in your application.