The Mandelbrot set is a type of fractal. Fractals are abstract objects used in mathematics to simulate naturally occurring objects. Fractals are unique in that they exhibit a self similar pattern within a self similar pattern indefinitely. The Mandelbrot set in particular was originally used in the study of complex dynamics at the begging of the 20th century by French mathematicians Pierre Fatou and Gaston Julia it wasn’t until march 1st 1980 that Benoit Mandelbrot first saw a visualization of the set. 
Consider:  z’=z^2+c where z is a complex number and c is a complex constant. Continually running z’ through this equation results in the Mandelbrot set.
The Mandelbrot set is a set of complex values that do not diverge when iterated repeatedly. Since the limiting case is that the iteration never passes |z|=2 and we cannot provide infinitely many iterations, we will use a set amount of iterations to demonstrate the Mandelbrot set.

Task
Write a program to make an image of the Mandelbrot set by performing the iteration for all values of c=x+iy on an N×N grid spanning the region where −2 ≤ x ≤ 2 and −2 ≤ y ≤ 2. Make a density plot in which grid points inside the Mandelbrot set are colored black and those outside are colored white.
Hint: You will probably find it useful to start off with quite a coarse grid, i.e., with a small value (perhaps NN = 100) —so that your program runs quickly while you are testing it. Once you are sure it is working correctly, increase the value of N to produce a final high-quality image of the shape of the set.

An example is shown below 

    `import numpy as np
     from matplotlib import colors, pyplot
     import time it

     xmin, xmax, xn = -2.0, +2.0, 1000
     ymin, ymax, yn = -2.0, +2.0, 1000
     maxN = 200
     horizon = 2
     def mandelbrot_set(xmin, xmax, ymin, ymax, xn, yn, maxN, horizon=2.0):
     X = np.linspace(xmin, xmax, xn, dtype=np.float32)
     Y = np.linspace(ymin, ymax, yn, dtype=np.float32)
     C = X + Y[:, None]*1j
     N = np.zeros(C.shape, dtype=int)
     Z = np.zeros(C.shape, np.complex64)
     for n in range(maxN):
         I = np.less(abs(Z), horizon)
         N[I] = n
         Z[I] = Z[I]**2 + C[I]
     N[N == maxN-1] = 0
     return Z, N

     if __name__ == '__main__':
     start = timeit.default_timer()
     log_horizon = np.log(np.log(horizon))/np.log(2)
     Z, N = mandelbrot_set(xmin, xmax, ymin, ymax, xn, yn, maxN, horizon)

     with np.errstate(invalid='ignore'):
         M = np.nan_to_num(N + 1 - np.log(np.log(abs(Z)))/np.log(2) + log_horizon)

     dpi = 150
     width = 10
     height = 10
     fig = plt.figure(figsize=(width, height), dpi=dpi)
     ax = fig.add_axes([0.0, 0.0, 1.0, 1.0], frameon=False, aspect=1)

     light = colors.LightSource(azdeg=90, altdeg=90)
     M = light.shade(M, cmap=plt.cm.hot, vert_exag=1.5,
                     norm=colors.PowerNorm(.2))
     plt.imshow(M, extent=[xmin, xmax, ymin, ymax])
     ax.set_xticks([])
     ax.set_yticks([])

     plt.show()
     stop = timeit.default_timer()
     print(stop - start)`     

