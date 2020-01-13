# Welcome to the hello-opengl-es wiki!

OpenGLとはマルチプラットフォーム対応で様々なOS上で動き、GPUへのアクセスを可能にするグラフィクスAPIです。<br>
<br>
2018/06/05にAppleがiOSに関して、[OpenGL ESのdeprecated(非推奨)](https://developer.apple.com/jp/ios/whats-new/#deprecationsandremovedapis)を発表を行いました。<br>
それに伴い、自社開発のMetal APIへの移行が推奨されており、将来的には必須化が予想されます。<br>
<br>
ここでは来たる次世代グラフィックAPIに対応するために、OpenGLを学ぶことでグラッフィくAPIの基礎を固めることを目的とした学習メモとサンプルコードなどをまとめます。

## OpenGLから次世代APIへの移行について
OpenGLは高度にハードウェアが抽象化されていることから高い利便性を誇っていましたが、
近年のGPUをはじめとしたハードウェアの進化に対して、抽象化に起因するに性能上のオーバーヘッドが生じてしまい、ハードウェアの限界性能を引き出せなくなってきている問題を抱えていました。<br>
オーバーヘッドの増加に伴う描画効率の低下は電力効率の低下にも直結するため、モバイル機器など電力供給の限られるデバイスにおいて効率面での影響は無視できません。<br>
<br>
近年では各プラットフォームにおいて、OpenGLよりも低レベルな制御を可能とする次世代グラフィックAPIに対応が進んでいます。

| プラットフォーム  | 次世代グラフィックAPI |
| ---- | ---- |
|  iOS |  Metal  |
|  Android |  Vulkan  |
|  Windows |  Direct3D 12  |
|  Web browser |  WebGPU  |








### 参考サイト
* [[Apple Developer サイト] Metal API](https://developer.apple.com/jp/metal/)
* [[Android Developers] ](https://developer.android.com/guide/topics/graphics/opengl?hl=ja)
* [[Android Developers] Vulkan グラフィック API](https://developer.android.com/ndk/guides/graphics?hl=ja)

### 参考書籍
* マルチプラットフォームのためのOpenGL ES入門 基礎編―Android/iOS対応グラフィックスプログラミング
* 初めてのOpenGL ES