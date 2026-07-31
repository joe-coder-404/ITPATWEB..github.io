<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Delphi reCAPTCHA v2 Test</title>

  <script src="https://www.google.com/recaptcha/api.js" async defer></script>

  <style>
    #result {
      margin-top: 10px;
      font-weight: bold;
    }
  </style>
</head>

<body>

  <h2>Verify you're human</h2>

  <div class="g-recaptcha"
       data-sitekey="6LdeqOsrAAAAAPkG8Ht1RhUk-xYvRPCODkmrvcNm">
  </div>

  <br>

  <button onclick="sendToken()">Submit</button>

  <p id="result"></p>

  <script>

    function sendToken() {
      var token = grecaptcha.getResponse();

      if (token.length === 0) {
        document.getElementById("result").innerText =
          "❌ Please complete the reCAPTCHA!";
        return;
      }

      document.getElementById("result").innerText =
        "✅ CAPTCHA complete!";

      // Encode the token so it is safe in the URL
      var encodedToken = encodeURIComponent(token);

      // Navigate to the same page with the token in the URL
      window.location.href = window.location.pathname + "?token=" + encodedToken;
    }

    function resetCaptcha() {
      grecaptcha.reset();
      document.getElementById("result").innerText = "";
    }

  </script>

</body>
</html>
