>_Markdown of literate Haskell program. Program source:_ [/play/S2_Free/E08_GuidedWalk.lhs](../blob/master/play/S2_Free/E08_GuidedWalk.lhs)


-- WORK in progress

~~~ {.haskell}
module S2_Free.E08_GuidedWalk where
~~~

~~~ {.haskell}
import Control.Monad
import Control.Monad.Free (Free(..))
import PolyGraph.Common.DslSupport (interpretInM)
import PolyGraph.Common.DslSupport.Coproduct ((:+:))
~~~

~~~ {.haskell}
import FreeDSL.VWalk
import S2_Free.E07_ChoiceDSL
~~~

~~~ {.haskell}
import Control.Monad.State.Strict (runStateT)
import PolyGraph.ReadOnly.Graph (AdjacencyIndex(..))
~~~

~~~ {.haskell}
import qualified Instances.ListGraphs as ListGraphs
import S1_Cstr.E05_Samples (bipartiteGraph)
~~~

~~~ {.haskell}
type GuidedWalkDSL v  = Free ((VWalkInstructions v) :+: (ChoiceInstructions v))
~~~

~~~ {.haskell}
{-
interpretGuidedWalk :: forall g v e t r. (Show v, Read v, Eq v, AdjacencyIndex g v e t) =>
                               GuidedWalkDSL v r -> g  -> StateT [v] IO r
interpretGuidedWalk prog g  = interpretInM g prog
-}

runGuidedWalkFull :: forall  g v e t r  . (Show v, Read v, Eq v, AdjacencyIndex g v e t) => 
                               GuidedWalkDSL v r -> g -> v -> IO (r, [v])
runGuidedWalkFull program g v = runStateT (interpretInM g program) [v] -- ([] is empty initial state)

runGuidedWalk :: forall g v e t r . (Show v, Read v, Eq v,  AdjacencyIndex g v e t) => 
                               GuidedWalkDSL v r -> g -> v -> IO r
runGuidedWalk program g  =  liftM fst . runGuidedWalkFull program g
~~~

~~~ {.haskell}
{-
Note ugly type hint
-}
guidedStep ::  forall v.  GuidedWalkDSL v ()
guidedStep  = do
     neighVs <- getNeighbors                        -- WalkDSL
     next    <- choose neighVs :: GuidedWalkDSL v v -- ChoiceDSL
     walkTo next                                    -- WalkDSL
     return ()
~~~

~~~ {.haskell}
sampleWalk ::  Int -> GuidedWalkDSL v [v]
sampleWalk steps = do
   forM_ [1..steps] (const guidedStep)
   walk <- history                                  -- WalkDSL
   return walk
~~~

~~~ {.haskell}
testGraph = bipartiteGraph ([0..3], [10..11]) :: ListGraphs.GEdges Int

testWalk :: IO [Int]
testWalk = runGuidedWalk (sampleWalk 3) testGraph 0 
~~~
