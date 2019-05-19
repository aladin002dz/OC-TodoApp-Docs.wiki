# Performance Recommendations

* Minifying JavaScript files can reduce payload sizes and script parse time, JavaScript minification refers to the process of removing unnecessary or redundant data, like white space characters, new line character, comments, which are used to add readability to the code but are not required for it to execute.
* Images compression and appropriately sizing, which means faster downloads and less data consumption, and replace icons by font-icons to reduce time of interactions. Also appropriately size images, no need for huge images for small display areas of few pixels.
* Deferring all non-critical JS and CSS, by default when browser encounters an external script it has to stop and execute it before it can continue parsing the HTML. there are 3 ways to do it:
        * Make JavaScript Asynchronous by using the “async” attribute eg: 
        ```javascript
        <script *async* src=””></script>
        ```
        * Defer the unnecessary scripts for rendering the initial page, until the end.
* Serve static assets with an efficient cache policy, for more details about best practices for cache control visit the link here: https://medium.com/pixelpoint/best-practices-for-cache-control-settings-for-your-website-ff262b38c5a2
