`addDeltaAnnotation' :: GHC.AnnKeywordId -> AP ()`

The standard way to lookup an annotation. Takes an annotation and then uses the location to look it up in the `ApiAnns` map.

`addDeltaAnnotationAfter' :: GHC.AnnKeywordId -> AP ()`





`addDeltaAnnotationLs' :: GHC.AnnKeywordId -> Int -> AP ()`

Used when there are multiple occurrences of an annotation in a specific span but they are interspersed between other elements. For example, the clauses in an `If` expression can be separated by semi colons.

```
    annotateG _ (GHC.HsIf _ e1 e2 e3) = do
      addDeltaAnnotation GHC.AnnIf
      annotatePC e1
      addDeltaAnnotationLs GHC.AnnSemi 0
      addDeltaAnnotation GHC.AnnThen
      annotatePC e2
      addDeltaAnnotationLs GHC.AnnSemi 1
      addDeltaAnnotation GHC.AnnElse
      annotatePC e3
```


`addDeltaAnnotations' :: GHC.AnnKeywordId -> AP ()`

Add a contiguous sequence of annotations. In the following example, we allow any number of AnnOpenP (`(`) before the body of our expression.

```
  annotateTyClass :: (AnnotateGen a, AnnotateGen ast)
                  => GHC.Located a -> [GHC.Located ast] -> Wrapped ()
  annotateTyClass ln tyVars = do 
      addDeltaAnnotations GHC.AnnOpenP
      applyListAnnotations (prepareListAnnotation [ln] 
                        ++ prepareListAnnotation (take 2 tyVars))
      addDeltaAnnotations GHC.AnnCloseP
      mapM_ annotatePC (drop 2 tyVars)
```


`addDeltaAnnotationsInside' :: GHC.AnnKeywordId -> AP ()`

Like `AnnDeltaAnnotation` but filters out Annotations lieing outside the srcspan.


`addDeltaAnnotationsOutside' :: GHC.AnnKeywordId -> KeywordId -> AP ()`

Hanging, very much like `After`


`addDeltaAnnotationExt' :: GHC.SrcSpan -> GHC.AnnKeywordId -> AP ()`

Ext stands for External. This is used to add Annotations which are not in the ApiAnns map for whatever reason.


`addEofAnnotation' :: AP ()`

Special case to mark the EOF position



