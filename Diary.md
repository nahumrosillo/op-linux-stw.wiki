# Sat, 11th February

# Fri, 10th February

* Added **CommandControl** and **AxisControl** interfaces.
 * I applied the Command Pattern.
 * You can create a lot of commands for your buttons, keys and axis control.

*  Added **ProfileControll** class.
 *  It class encapsules a commands group and maps commands and buttons too.

* Added **ListenerController** interface.
 * It is the common interface between all controller. It use event listening.

* Added **PollingController** interface.
 * It is the common interface between all controller. It use event polling.

* Added **XBox360PadListener** class.
 * It a concrete class of **ListenerController**. It needs a **ProfileControl** instance.

* Added **XBox360PadPooling** class.
 * It a concrete class of **PollingController**. It needs a **ProfileControl** instance.

# Thu, 9th February

* **Experience** has been modified. You can now build a **Playable** with a specific level.
* Added **Hero** class and **Mutant** class. Both inherit from **Playable**.

* Added **Playable** interface.
 * it encapsules commom behavior between Heroes and Mutants.
 * Each Playable has a **Stats** and **Experience** attribute.

* Added **PlayableFactory** class.
 * It is responsible for creating Heroes and Mutants.
 * It has *createHero()* method and *createPlayableFromJSON()* method.

# Wed, 8th February

 * Added **Stats** and **Experience** interfaces.
 * **Stats** interface:
  * Encapsule attributes and it behavior when a Hero or Enemy.
  * Each concrete class will increment some specific attributes.
 * **Experience** interface:
  * Control experience and level up for each hero and enemy.
  * It requiere a **Stats** bject.

 * Added 3 concrete classes. They implement **Stats** interface.
  * **Intermediate** class: It does not stand out at all.
  * **Savage** class: :+1: Strenght and Speed. :-1: Defend and Health.
  * **Defensive** class: :+1: Defend and Health. :-1: Strenght and Speed.

 * Added a concrete class. They implement **Experience** interface.
  * **LinealExperience** class: Attibutes increment linearly when it level up.

 * Added tests for each class.