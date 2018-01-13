To use **Mallet**, you simply need to import classes and start building, the first step is to create you application class by extending the class of the desired framework:

    import { IWebGLResourceContext, WebGLApp } from 'mallet';
    
    class MyApp extends WebGLApp {
        
        /**
        * The config method is executed during construction and before the component is linked to the render target
        */
        public config(): void {
           // do things here like create game objects or setup logging
        }

        /**
        * The init method is executed after Angular app has been linked and configured
        */
        public init(resourceContext: IWebGLResourceContext): void | Promise<any> {
            // create camera, renderer, etc. here
            // your app will start running after any operations triggered resolve
        }
    }

At a minimum, your app needs to implement the `config` and `init` methods. 