## What are kernels

Kernels are a representation of a probability density function (pdf). In cluster analysis, they are used to describe the influence of a point on another.

## Built-In Kernels

#### Uniform
This is the shape of a uniform kernel
```
    * * * * * * * * *
    *               *
    *               *
    *               *
* * *               * * *
```

The value is `1` between `-windowSize` and `windowSize`. Everywhere else it is `0`.

#### Linear
This is the shape of a linear kernel
```
              *
            *   *
          *       *
        *           *
      *                *
    *                    *
* *                        * *
```

The value is `windowSize - distance` between `-windowSize` and `windowSize`. Everywhere else it is `0`.

#### Gaussian
This is the shape of a Gaussian kernel
```
               *
             *   *
            *     *
           *       *
          *         *
       *               *
 *                           *
```

The value is `e^(-0.5 * distance / windowSize)`. <br/> <sub>*This function approaches `0`, but will never reach `0`.*</sub>

## Sample Custom Kernel

```cs
using ClusterF_ck.Kernels;

public struct CustomKernel : IKernel
{
    private double _window;

    public CustomKernel(double window)
    {
        _window = window;
    }

    public double WeighDistance(double distanceSquared)
    {
       // This is a normal distribution (A.K.A. a Gaussian distribution)
       // however, any function could take its place.

       // e^(-0.5(x/n))
       return Math.Exp(-0.5 * distanceSquared / (_window * _window)))
    }
}
```

`ClusterF_ck` uses distance squared as the argument for `WeightDistance` for optimization purposes. **Do not** return the weight squared.