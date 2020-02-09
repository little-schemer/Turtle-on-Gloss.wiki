Turtle Graphics on Gloss
========================

[Gloss](http://hackage.haskell.org/package/gloss) を使った [Turtle Graphics](https://en.wikipedia.org/wiki/Turtle_graphics) を作ってみました。

Gloss については [こちら](https://qiita.com/lotz/items/eb73e62a64bc208c2dd6) の記事が参考になる と思います。

含まれるファイル
----------------

``` {.example}
app / Main.hs               -- 実験用

sample
├ circle.hs         -- 複数の円を同時に描く
├ dragonCurve.hs    -- ドラゴン曲線を描く
├ kochCurve.hs      -- Koch 曲線を描く
├ spiral.hs         -- らせんを描く
└ star.hs           -- 星を描く

src / Graphics
      ├ Turtle.hs    -- Turtle Graphics 本体
      └ L_system.hs  -- L-System
```

Sample の実行法
---------------

-   `stack build` を実行することで sample ディレクトリ以下にあるファイルがコンパイルされ、
    `Circle, Spiral, KochCurve, DragonCurve, Star` といったファイルが作られます。
-   `stack exec Circle` や `stack exec Spiral` を実行すると図形が描画されます。

![circle](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/6228/6865a89a-4336-4fec-cb4a-1e38ea09ec43.png)

![Dragon_Curve](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/6228/a9c8f90a-23d8-31ab-13d0-9196d6c13c1e.png)

![Koch_Curve](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/6228/c71e388d-c051-3ba8-8367-ecc4d447a2af.png)


Turtle Graphics の使い方
------------------------

使用例を示します。

``` {.haskell}
import           Graphics.Gloss
import           Graphics.Turtle

main :: IO ()
main = runTurtle window white 20 [(st, cmdLst)]
  where
    window = initDisp
    st     = initST
    cmdLst = [forward 200, left 120, forward 200, left 120, forward 200]
```

`runTurtle` の型は次のようになってます。

``` {.haskell}
runTurtle :: Display                -- gloss の描画モード
          -> Color                  -- gloss の背景色
          -> Int                    -- 1 秒あたりのステップ数
          -> [(TurtleST, [Command]) -- 亀のデータ
          -> IO ()
```

`Display` および `Color` は `gloss` の `simulate` 関数に渡すものです。
詳しくは [こちら](https://qiita.com/lotz/items/eb73e62a64bc208c2dd6) を参照してください。

`Display` は `initDisp` で既定値に設定することが可能です。

``` {.haskell}
initDisp :: Display
initDisp = InWindow "Turtle Graphics" (800, 600) (10, 10)
```

`TurtleST` は亀の初期値です。

``` {.haskell}
data TurtleST = TurtleST { angle    :: Float -- ^ 亀の向き
                         , point    :: Point -- ^ 亀の位置
                         , penColor :: Color -- ^ ペンの色
                         , pen      :: Bool  -- ^ up or down
                         , mark     :: Bool  -- ^ 亀のマーク
                         } deriving Show
```

`TurtleST` は `initST` で既定値を設定できますが、自分で設定することも可能です。

``` {.haskell}
initST = TurtleST { angle    = 0
                  , point    = (0, 0)
                  , penColor = black
                  , pen      = True
                  , mark     = True }
```

`Command` は亀に実行させる命令です。

Turtle Graphics のコマンド
--------------------------

各コマンドの型は次のようになっています。

``` {.haskell}
type PrimitiveCommand = TurtleST -> (Picture, TurtleST)

type Command = [PrimitiveCommand]
```

`PrimitiveCommand` は `TurtleST` を受け取り、図形 (Picture) とコマンド実行後の `TurtleST` を返します。

`Command` は `PrimitiveCommand` のリストになっており、通常はこちらを使用しま す。

| コマンド         | 省略形 | 動作 |
|:-----------------|:-------|:----------------------------------------|
| forward n        | fd n   | 亀が n だけ前進する。 ペンが下りていれば線を描く。 |
| quickForward n   | qf n   | forward より高速に前進する。 |
| backward n       | bk n   | 亀が n だけ後退する。 ペンが下りていれば線が描く。 |
| left th          | lt th  | 亀が th 度だけ左旋回する。 |
| quickLeft th     | ql th  | left より高速に左旋回する。 |
| right th         | rt th  | 亀が th 度だけ右旋回する。 |
| quickRight th    | qr th  | right より高速に右旋回する。 |
| goto p           | --     | 亀が p の位置へ移動する。亀の向きは変らない。ペンが下りていれば線を描く。 |
| penDown          | pd     | 亀のペンを下げる。亀が移動すると線が描かれる。 |
| penUp            | pu     | 亀のペンを上げる。亀が移動しても線は描かれない。 |
| setAngle th      | --     | 亀の向きを th 度に設定する。 |
| setPoint p       | --     | 亀の位置を p に設定する。 |
| setColor c       | --     | 亀のペンの色を c に設定する。 |
| drawPolygonL n m | --     | 一辺の長さが m の正 n 角形を左回りに描く。 |
| drawPolygonR n m | --     | 一辺の長さが m の正 n 角形を右回りに描く。 |
| drawCircle r     | --     | 亀の位置を中心に、半径 r の円を描く。 |
| drawArcL th r    | --     | 中心角 th , 半径 r の円弧を左回りに描く。 |
| drawArcR th r    | --     | 中心角 th , 半径 r の円弧を右回りに描く。 |



