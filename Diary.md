# Thu, 9th February

* Added **Playable** interface.
 * it encapsules commom behavior between Heroes and Mutants.
 * Each Playable has a **Stats** and **Experience** attribute.

* Added **PlayableFactory** class.
 * It is responsible for creating Heroes and Mutants.
 * At this time, it only has *createHero()* method.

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