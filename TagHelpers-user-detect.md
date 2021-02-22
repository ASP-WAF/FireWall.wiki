in the `<body>` or `<script>` tags allow you to **inject** and **enable** the user discovery framework.
````HTML
<body firewall-detect>
<!-- your content-->

<body/>
````
If you customized the default script and you would like the firewall to use the new script you can specify the custom script using the user-detection attribute, the bellow sample shows this.

````HTML
<body firewall-detect user-detection="~/js/UserDetect.js">
   <!-- your content-->

<body/>
````


````HTML
<body>
    <!-- your content-->


    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
    <script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
    <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>
    <script firewall-detect></script>
    @RenderSection("Scripts", required: false)

    <script firewall-detect></script>
<body/>
````