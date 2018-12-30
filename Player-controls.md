# General idea
The player is represented by the _Player_ _NetworkBehaviour_. This class on startup determines which role it should play and adds corresponding _PlayerInputController_ to the same game object it's attached to. These _PlayerInputController_ (currently _WizardInput_, _ApprenticeInput_, _SpectatorInput_ inherit the _PlayerInputController_ that already has the _CameraDirectionController_ and _MovementController_ attached.

When the particular input needs to perform _Action_, it calls _PlayerInputController_ method _TriggerActionEvent_ and the _Player_ object takes care of the raised event. 

PlayerInputControllers need to override the _Bootstrap_ method in which they add all the necessary components and general setup. This method will be called during the _Player_ initialization.

 # Interactions

Currently, player-world interactions are handled by the _InteractionsController_ component that should be added in the _Bootstrap_ method. When you add _InteractionsController_, you need to call the _Setup_ method. It accepts Camera it should use for Raycasting, maximum interaction distance and the function that returns the boolean value of true if the player gives the needed input for the interaction.

If the interaction is successful, the _PlayerInteracted_ event will be raised with _InteractionEventArgs_. Every _Interactable_ object knows which _Action_ should be executed on interaction, and _PlayerInputController_ should be subscribed to the _PlayerInteracted_ event. Also, there are events for cases when the player has lost sight of an interactable object and when the player has started looking at a new interactable object, which might be useful in some cases.


# P.S.

The way it works for the wizard atm is that the interactable objects that can be used for charging, have _DrawEnergyAction_ associated with them. This action tells the _WizardInput_ that it should start charging, which changes the inner state of the _WizardInput_ to charging. 

The C# events are used heavily as I believe it allows easy separation of business logic from animation triggers by having multiple different components be subscribed to them.

