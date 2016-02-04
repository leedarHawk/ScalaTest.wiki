Type classes (introduced in the Haskell programming language) offer an alternative approach. Type classes are not interfaces which classes must implement. Instead a type class requires an instance to “glue” each member to the type class. When I say “glue” the member classes to the type class, I mean that each instance will provide the methods that the type class requires in terms of a particular member class. For example, if I have a Flammable type class and a House class, I can create a HouseIsFlammable instance that specifies how the House class satisfies Flammable.

We can implement type classes in Scala using implicit parameters. The basic idea is that we create a trait (Flammable[T]), along with implicit objects which “glue” the supported classes to new our type class (e.g. WoodIsFlammable). Each object corresponds to a single supported class (e.g. Wood). It implements the trait in terms of that class (e.g. Flammable[Wood]), and implements the trait’s methods (e.g. burn) in terms of the supported class.

Then when we want to use the type class, we make sure the instances are in scope and Scala’s compiler will automatically pick up those instances for us.
```scala
case class Alcohol(liters:Double)
case class Water(liters:Double)

case class Fire(heat:Double)
trait Flammable[A] {
  def burn(fuel:A): Fire
}

implicit object AlcoholIsFlammable extends Flammable[Alcohol] {
  def burn(fuel:Alcohol) = Fire(120.0)
}

def setFire[T](fuel:T)(implicit f:Flammable[T]) = f.burn(fuel)

setFire(Alcohol(1.0)) // ok
setFire(Water(1.0)) // FAIL
```