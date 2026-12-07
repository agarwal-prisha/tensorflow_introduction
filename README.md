The notebook records me studying Tensorflow.

## What I practised

1. **Creating tensors.** Created scalars, vectors, matrices and a 3D tensor. Checked their shapes, counted their elements and used `tf.Variable` to change a stored value.
2. **Working with matrices.** Tried element-by-element multiplication and matrix multiplication. Also used a small matrix to practise selecting a row, changing its shape and adding up each column.
3. **Exploring activation functions.** Calculated a weighted sum and tried ReLU, Leaky ReLU, sigmoid and tanh. Passing the same five numbers through each function helped me see how their outputs differ.
4. **Calculating a gradient.** Used `tf.GradientTape` on the simple expression `w ** 2`. At `w = 5`, the value was 25 and the gradient was 10.
5. **Working with image data.** Used `tf.data.Dataset` to pair inputs with labels and group examples into batches. Then loaded CIFAR-10 and used Matplotlib to display 18 images in a grid, each with its numeric label.
