>_Markdown of literate Haskell program. Program source:_ [/play/S2_Free/E03_BFS.lhs](../blob/master/play/S2_Free/E03_BFS.lhs)


2.03 Free Polymorphism.  DSL for Breadth-first Search Traversal, Part 2.
------
GraphPlay is about polymorphism and in my last example I have calculated distance using integers, how lame!  
Clearly, I should be able to do better. 
~~~ {.haskell}
module S2_Free.E03_BFS (allThisHardWork, sameAsBefore) where
~~~

We will be expanding on my previous example
~~~ {.haskell}
import qualified S2_Free.E02_BFS as E02
~~~

I need the same imports
~~~ {.haskell}
import FreeDSL.BFS.VTraversal
import qualified FreeDSL.BFS.Interpreter as Interpreter
import Data.Maybe (fromJust)
import Control.Monad
import Control.Monad.Loops
import qualified Instances.ListGraphs as ListGraphs
import qualified Test.QuickCheck as Property
~~~

_Generalization:_
Previous example distance calculation started by annotating root vertex with 0 and performed this at every vertex: 
```
adjustAnnotation (+ 1)
```
Each vertex contributed some information (integer weight of 1) and the information type (Int) itself knew how to 
aggregate (+).  
This has a clear path to generalization: I will replace Integer with a general type 'a'
I need some annotating function annF :: v -> a and my new type 'a' needs to have monoid characteristics
('0' becomes mempty and (+) becomes mappend):
~~~ {.haskell}
generalizedDistance :: (Eq v, Monoid a) => 
                             (v -> a) -> v -> v -> VTraversal a v a
generalizedDistance annF root to = do
     (rootWithAnnotation root mempty) 
     untilM_ ( nextVertex >>= maybe (return Nothing) (adjustAnnotation . mappend . annF))
        (E02.termination to)
     (liftM fromJust) . getAnnotationAt $ to 
~~~

I need to tell Haskell to aggregate Integers using (+ and 0):
~~~ {.haskell}
newtype PlusInt = PlusInt { getSum :: Int } deriving Show
instance  Monoid (PlusInt) where
    mempty = PlusInt 0
    PlusInt x `mappend` PlusInt y = PlusInt (x + y)
~~~

Now I can check that my generalized function produces expected results:
~~~ {.haskell}
distanceFrom00'' to = getSum $ Interpreter.runBFS 
                       (generalizedDistance (const $ PlusInt 1) (0,0) to) E02.myGraph

sameAsBefore :: IO()
sameAsBefore = Property.quickCheck $ 
         E02.sameAsAddingCoordinates distanceFrom00''
~~~

And here is why I love Haskell, same code only using list monoid instead of PlusInt:
~~~ {.haskell}
shortestPathFrom00 to = Interpreter.runBFS 
                         (generalizedDistance ((\v -> [v])) (0,0) to) E02.myGraph
~~~

So here we have it:
~~~ {.haskell}
allThisHardWork :: IO()
allThisHardWork = do
  putStrLn "Distance from 00 to 55 is: \n"
  putStrLn $ show $ distanceFrom00'' (5,5)
  putStrLn "And shortest path is: \n" 
  putStrLn $ show $ shortestPathFrom00 (5,5)
~~~
