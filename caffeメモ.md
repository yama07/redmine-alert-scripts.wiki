```
$ LDFLAGS="-L/usr/lib/x86_64-linux-gnu" INCLUDE_DIRS="/usr/include" make all
CXX/LD -o .build_release/tools/convert_imageset.bin
.build_release/lib/libcaffe.so: `cv::imread(cv::String const&, int)' に対する定義されていない参照です
.build_release/lib/libcaffe.so: `cv::String::allocate(unsigned long)' に対する定義されていない参照です
.build_release/lib/libcaffe.so: `cv::String::deallocate()' に対する定義されていない参照です
.build_release/lib/libcaffe.so: `cv::imencode(cv::String const&, cv::_InputArray const&, std::vector<unsigned char, std::allocator<unsigned char> >&, std::vector<int, std::allocator<int> > const&)' に対する定義されていない参照です
collect2: error: ld returned 1 exit status
```

```
$ ls /usr/local/lib/
libopencv_calib3d.so               libopencv_cudaoptflow.so        libopencv_objdetect.so
libopencv_calib3d.so.3.1           libopencv_cudaoptflow.so.3.1    libopencv_objdetect.so.3.1
libopencv_calib3d.so.3.1.0         libopencv_cudaoptflow.so.3.1.0  libopencv_objdetect.so.3.1.0
libopencv_core.so                  libopencv_cudastereo.so         libopencv_photo.so
libopencv_core.so.3.1              libopencv_cudastereo.so.3.1     libopencv_photo.so.3.1
libopencv_core.so.3.1.0            libopencv_cudastereo.so.3.1.0   libopencv_photo.so.3.1.0
libopencv_cudaarithm.so            libopencv_cudawarping.so        libopencv_shape.so
libopencv_cudaarithm.so.3.1        libopencv_cudawarping.so.3.1    libopencv_shape.so.3.1
libopencv_cudaarithm.so.3.1.0      libopencv_cudawarping.so.3.1.0  libopencv_shape.so.3.1.0
libopencv_cudabgsegm.so            libopencv_cudev.so              libopencv_stitching.so
libopencv_cudabgsegm.so.3.1        libopencv_cudev.so.3.1          libopencv_stitching.so.3.1
libopencv_cudabgsegm.so.3.1.0      libopencv_cudev.so.3.1.0        libopencv_stitching.so.3.1.0
libopencv_cudacodec.so             libopencv_features2d.so         libopencv_superres.so
libopencv_cudacodec.so.3.1         libopencv_features2d.so.3.1     libopencv_superres.so.3.1
libopencv_cudacodec.so.3.1.0       libopencv_features2d.so.3.1.0   libopencv_superres.so.3.1.0
libopencv_cudafeatures2d.so        libopencv_flann.so              libopencv_ts.a
libopencv_cudafeatures2d.so.3.1    libopencv_flann.so.3.1          libopencv_video.so
libopencv_cudafeatures2d.so.3.1.0  libopencv_flann.so.3.1.0        libopencv_video.so.3.1
libopencv_cudafilters.so           libopencv_highgui.so            libopencv_video.so.3.1.0
libopencv_cudafilters.so.3.1       libopencv_highgui.so.3.1        libopencv_videoio.so
libopencv_cudafilters.so.3.1.0     libopencv_highgui.so.3.1.0      libopencv_videoio.so.3.1
libopencv_cudaimgproc.so           libopencv_imgcodecs.so          libopencv_videoio.so.3.1.0
libopencv_cudaimgproc.so.3.1       libopencv_imgcodecs.so.3.1      libopencv_videostab.so
libopencv_cudaimgproc.so.3.1.0     libopencv_imgcodecs.so.3.1.0    libopencv_videostab.so.3.1
libopencv_cudalegacy.so            libopencv_imgproc.so            libopencv_videostab.so.3.1.0
libopencv_cudalegacy.so.3.1        libopencv_imgproc.so.3.1        pkgconfig
libopencv_cudalegacy.so.3.1.0      libopencv_imgproc.so.3.1.0      python2.7
libopencv_cudaobjdetect.so         libopencv_ml.so                 python3.4
libopencv_cudaobjdetect.so.3.1     libopencv_ml.so.3.1
libopencv_cudaobjdetect.so.3.1.0   libopencv_ml.so.3.1.0
```

```
$ ls /usr/lib/x86_64-linux-gnu/libopencv_*
/usr/lib/x86_64-linux-gnu/libopencv_calib3d.a            /usr/lib/x86_64-linux-gnu/libopencv_ml.a
/usr/lib/x86_64-linux-gnu/libopencv_calib3d.so           /usr/lib/x86_64-linux-gnu/libopencv_ml.so
/usr/lib/x86_64-linux-gnu/libopencv_calib3d.so.2.4       /usr/lib/x86_64-linux-gnu/libopencv_ml.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_calib3d.so.2.4.8     /usr/lib/x86_64-linux-gnu/libopencv_ml.so.2.4.8
/usr/lib/x86_64-linux-gnu/libopencv_contrib.a            /usr/lib/x86_64-linux-gnu/libopencv_objdetect.a
/usr/lib/x86_64-linux-gnu/libopencv_contrib.so           /usr/lib/x86_64-linux-gnu/libopencv_objdetect.so
/usr/lib/x86_64-linux-gnu/libopencv_contrib.so.2.4       /usr/lib/x86_64-linux-gnu/libopencv_objdetect.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_contrib.so.2.4.8     /usr/lib/x86_64-linux-gnu/libopencv_objdetect.so.2.4.8
/usr/lib/x86_64-linux-gnu/libopencv_core.a               /usr/lib/x86_64-linux-gnu/libopencv_ocl.a
/usr/lib/x86_64-linux-gnu/libopencv_core.so              /usr/lib/x86_64-linux-gnu/libopencv_ocl.so
/usr/lib/x86_64-linux-gnu/libopencv_core.so.2.4          /usr/lib/x86_64-linux-gnu/libopencv_ocl.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_core.so.2.4.8        /usr/lib/x86_64-linux-gnu/libopencv_ocl.so.2.4.8
/usr/lib/x86_64-linux-gnu/libopencv_features2d.a         /usr/lib/x86_64-linux-gnu/libopencv_photo.a
/usr/lib/x86_64-linux-gnu/libopencv_features2d.so        /usr/lib/x86_64-linux-gnu/libopencv_photo.so
/usr/lib/x86_64-linux-gnu/libopencv_features2d.so.2.4    /usr/lib/x86_64-linux-gnu/libopencv_photo.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_features2d.so.2.4.8  /usr/lib/x86_64-linux-gnu/libopencv_photo.so.2.4.8
/usr/lib/x86_64-linux-gnu/libopencv_flann.a              /usr/lib/x86_64-linux-gnu/libopencv_stitching.a
/usr/lib/x86_64-linux-gnu/libopencv_flann.so             /usr/lib/x86_64-linux-gnu/libopencv_stitching.so
/usr/lib/x86_64-linux-gnu/libopencv_flann.so.2.4         /usr/lib/x86_64-linux-gnu/libopencv_stitching.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_flann.so.2.4.8       /usr/lib/x86_64-linux-gnu/libopencv_stitching.so.2.4.8
/usr/lib/x86_64-linux-gnu/libopencv_gpu.a                /usr/lib/x86_64-linux-gnu/libopencv_superres.a
/usr/lib/x86_64-linux-gnu/libopencv_gpu.so               /usr/lib/x86_64-linux-gnu/libopencv_superres.so
/usr/lib/x86_64-linux-gnu/libopencv_gpu.so.2.4           /usr/lib/x86_64-linux-gnu/libopencv_superres.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_gpu.so.2.4.8         /usr/lib/x86_64-linux-gnu/libopencv_superres.so.2.4.8
/usr/lib/x86_64-linux-gnu/libopencv_highgui.a            /usr/lib/x86_64-linux-gnu/libopencv_ts.a
/usr/lib/x86_64-linux-gnu/libopencv_highgui.so           /usr/lib/x86_64-linux-gnu/libopencv_ts.so
/usr/lib/x86_64-linux-gnu/libopencv_highgui.so.2.4       /usr/lib/x86_64-linux-gnu/libopencv_ts.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_highgui.so.2.4.8     /usr/lib/x86_64-linux-gnu/libopencv_ts.so.2.4.8
/usr/lib/x86_64-linux-gnu/libopencv_imgproc.a            /usr/lib/x86_64-linux-gnu/libopencv_video.a
/usr/lib/x86_64-linux-gnu/libopencv_imgproc.so           /usr/lib/x86_64-linux-gnu/libopencv_video.so
/usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.2.4       /usr/lib/x86_64-linux-gnu/libopencv_video.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.2.4.8     /usr/lib/x86_64-linux-gnu/libopencv_video.so.2.4.8
/usr/lib/x86_64-linux-gnu/libopencv_legacy.a             /usr/lib/x86_64-linux-gnu/libopencv_videostab.a
/usr/lib/x86_64-linux-gnu/libopencv_legacy.so            /usr/lib/x86_64-linux-gnu/libopencv_videostab.so
/usr/lib/x86_64-linux-gnu/libopencv_legacy.so.2.4        /usr/lib/x86_64-linux-gnu/libopencv_videostab.so.2.4
/usr/lib/x86_64-linux-gnu/libopencv_legacy.so.2.4.8      /usr/lib/x86_64-linux-gnu/libopencv_videostab.so.2.4.8
```



