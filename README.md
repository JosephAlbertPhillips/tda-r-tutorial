# TDA Introduction Doc


This is Joseph Phillips’ document for working through [“Introduction to
the R package TDA”](https://arxiv.org/abs/1411.1830).

## Distance Functions and Density Estimators

Setting up the distance functions and density estimators via the
tutorial. This generates 400 points from the unit circle and runs the
distance function, distance-to-a-measure, k-nearest-neighbor density
estimator, gaussian kernel density estimator, and kernel distance
estimator on those points.

``` r
library(TDA)

set.seed(1)

X <- circleUnif(400)
Xlim <- c(-1.5, 1.5); Ylim <- c(-1.5, 1.5); by <- 0.04
Xseq <- seq(Xlim[1], Xlim[2], by=by)
Yseq <- seq(Ylim[1], Ylim[2], by=by)
Grid <- expand.grid(Xseq,Yseq)

computeSurfaces <- function(X, Grid) {
    list(   distance = distFct(X=X, Grid=Grid),
            DTM = dtm(X=X, Grid=Grid, m0=0.1),
            kNN = knnDE(X=X, Grid=Grid, k=60),
            KDE = kde(X=X, Grid=Grid, h=0.3),
            Kdist = kernelDist(X=X, Grid=Grid, h=0.3)
    )
}
```

The below code block is for rendering the images.

``` r
plotSurfaces <- function(surfaces, Xseq, Yseq) {
    par(mfrow = c(2, 3), mar = c(1, 1, 2, 1))
    for (surface in names(surfaces)) {
        persp(Xseq,Yseq,matrix(surfaces[[surface]],ncol=length(Yseq), nrow=length(Xseq)), 
        xlab="",ylab="",zlab="",theta=135,phi=45, ltheta=50, col=2, border=NA,
        main = surface, d=0.5, scale=FALSE, expand=3, shade=0.9)
        }
}

circle <- computeSurfaces(X, Grid)
plotSurfaces(circle, Xseq, Yseq)
```

<img src="README_files/figure-commonmark/unnamed-chunk-2-1.png"
style="width:100.0%" />

We see that the distance function (distance) and distance-to-a-measure
(DTM) are the lowest on the circle, while the k-nearest-neighbor density
estimator (kNN) and gaussian kernel density estimator (KDE) are the
largest at the circle.

Now, I want to uniformly sample the sine function to see how the
distance functions and density estimators compare.

``` r
set.seed(1)

t <- runif(400, -pi, pi)
X <- cbind(t, sin(t))
Xlim <- c(-1.2*pi, 1.2*pi); Ylim <- c(-1.5, 1.5); by <- 0.04
Xseq <- seq(Xlim[1], Xlim[2], by=by)
Yseq <- seq(Ylim[1], Ylim[2], by=by)
Grid <- expand.grid(Xseq,Yseq)

sine <- computeSurfaces(X, Grid)
plotSurfaces(sine, Xseq, Yseq)
```

<img src="README_files/figure-commonmark/unnamed-chunk-3-1.png"
style="width:100.0%" />

Similar to the circle example, distance and DTM are valleys along the
sine function, while kNN and KDE are peaks.
