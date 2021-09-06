### SRCNN: Super-Resolution Convolutional Neural Networks

  * [Image Super-Resolution Using Deep Convolutional Networks](http://mmlab.ie.cuhk.edu.hk/projects/SRCNN.html)
    * [[1501.00092] Image Super-Resolution Using Deep Convolutional Networks](https://arxiv.org/abs/1501.00092)
    * pdf: <https://arxiv.org/pdf/1501.00092.pdf>
  * [Image Super-Resolution Using Deep Convolutional Networks · Issue #218 · arXivTimes/arXivTimes](https://github.com/arXivTimes/arXivTimes/issues/218)
  * [tegg89/SRCNN-Tensorflow: Image Super-Resolution Using Deep Convolutional Networks in Tensorflow https://arxiv.org/abs/1501.00092v3](https://github.com/tegg89/SRCNN-Tensorflow)
  * [Convolutional Neural Network(CNN)による超解像](https://www.slideshare.net/ReiTakami/convolutional-neural-networkcnn)
  * [二次元画像を拡大したいと思ったことはありませんか？ - デー](http://ultraist.hatenablog.com/entry/2015/05/17/183436)
  * [deeplearning(chainer)で超解像やってみた - mikemoke blog](http://mikemoke.hatenablog.com/entry/2015/06/28/173501)

  * トレーニング時：高解像度（元画像）に対して、低解像度にした画像を作成し、それをBicubic補間で元の画像と同じサイズに引き伸ばしたものを入力とし、学習させる


#### FSRCNN: Fast Super-Resolution Convolutional Neural Networks

SRCNNの続編

  * [Accelerating the Super-Resolution
Convolutional Neural Network](http://personal.ie.cuhk.edu.hk/~ccloy/files/eccv_2016_accelerating.pdf)
  * [drakelevy/FSRCNN-TensorFlow: An implementation of the Fast Super-Resolution Convolutional Neural Network in TensorFlow](https://github.com/drakelevy/FSRCNN-TensorFlow)
  * [An Example of a Convolutional Neural Network for Image Super-Resolution—Tutorial \| Intel® Software](https://software.intel.com/en-us/articles/an-example-of-a-convolutional-neural-network-for-image-super-resolution-tutorial)

  1. 入力の低解像度画像を、Bicubicで高解像度のサイズに拡大しない
  2. 一旦Feature数を減らす
  3. 最後にDeconvolution layerで画像のサイズを上げる
  4. フィルタサイズを減らして、レイヤー数を増やす
  5. 拡大率を変えたい場合、Deconvolution layerの構成を変えてFine tuningをすればよい


### SRGAN

  * [[1609.04802] Photo-Realistic Single Image Super-Resolution Using a Generative Adversarial Network](https://arxiv.org/abs/1609.04802)
  * [Photo-Realistic Single Image Super-Resolution Using a Generative Adversarial Network · Issue #198 · arXivTimes/arXivTimes](https://github.com/arXivTimes/arXivTimes/issues/198)
  * [Twitter社が発表した超解像ネットワークをchainerで再実装 - 人工言語処理入門](http://hi-king.hatenablog.com/entry/2016/12/18/094146)

  * 高解像度化した画像と元々の画像とを見分ける敵対的ネットワークで学習させる
  * 損失関数を、ピクセルの平均二乗誤差ではなく、コンテントロス(VGG19の二乗誤差)＋敵対ロス（-log）にする
  * 解像度を上げるのに、Conv2dTransposeじゃなくSub-pixel convolution layersを使う
    * [[1609.05158] Real-Time Single Image and Video Super-Resolution Using an Efficient Sub-Pixel Convolutional Neural Network](https://arxiv.org/abs/1609.05158)
    * [tetrachrome/subpixel: subpixel: A subpixel convnet for super resolution with Tensorflow](https://github.com/tetrachrome/subpixel)


### RAISR

  * [Research Blog: Enhance! RAISR Sharp Images with Machine Learning](https://research.googleblog.com/2016/11/enhance-raisr-sharp-images-with-machine.html)

### Pixel Recursive Super Resolution

  * [Pixel Recursive Super Resolution](https://research.google.com/pubs/pub45953.html)
  * [グーグルの人工知能、今度は「モザイク画像の被写体を特定」する｜WIRED.jp](https://wired.jp/2017/02/10/google-ai-pictures-blur/)
  * [Google Brain super-resolution image tech makes “zoom, enhance!” real \| Ars Technica](https://arstechnica.com/information-technology/2017/02/google-brain-super-resolution-zoom-enhance/)


### 他

  * [Deconvolutionの代わりにPixel Shufflerを使う – ご注文は機械学習ですか？](http://musyoku.github.io/2017/03/18/Deconvolution%E3%81%AE%E4%BB%A3%E3%82%8F%E3%82%8A%E3%81%ABPixel-Shuffler%E3%82%92%E4%BD%BF%E3%81%86/)
  * [GANによる超解像がもたらす新しい方向性と「The Perception-Distortion Tradeoff」の話 - Think more, try less](http://keiku.hatenablog.jp/entry/2018/07/22/220158)
  * [Introduction to deep super resolution – Hiroto Honda – Medium](https://medium.com/@hirotoschwert/introduction-to-deep-super-resolution-c052d84ce8cf)
  * [コンピュータビジョンの最新論文調査 Single Image Super-Resolution 前編 · DeNA Engineers' Blog](https://engineer.dena.com/posts/2019.09/cv-papers-19-single-image-super-resolution-1/)

  * [Image Restoration by Solving IVP](https://arxiv.org/abs/2101.08987)
  * [Google AI Blog: High Fidelity Image Generation Using Diffusion Models](https://ai.googleblog.com/2021/07/high-fidelity-image-generation-using.html?m=1)
