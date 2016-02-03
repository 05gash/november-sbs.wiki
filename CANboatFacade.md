Canboat facade starts CANboat, and provides a queue of messages wrapped in a nice java object.

Usage:

Instantiate the facade by calling the constructor.

    CanBoatFacade canBoatFacade = new CanBoatFacade(CanBoatFacade.DEFAULT_OPTION);

DEFAULT_OPTION will get messages from the actisense-serial connector
DATAGEN_OPTION will get pseudorandom messages from a message generator - for testing

Start CANboat:

    canBoatFacade.start();

get the message Queue:

    canBoatFacade.getMessageQueue();

    
