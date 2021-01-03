<!DOCTYPE html>
<html lang="en">
<head>

  <style type="text/css">
    body {
      margin: 0;
      padding: 0;
     width: 100vw;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    canvas {
      position: absolute;
    }
  </style>
</head>
<body>
  <video id="video" width="720" height="560" autoplay muted></video>
  <script type="text/javascript">
  var video=document.getElementById("video")
  
  navigator.getUserMedia(
  { video: {} },
  stream => video.srcObject = stream,
  err => console.error(err)
  )
  
  
  </script>
  
</body>

</html>
