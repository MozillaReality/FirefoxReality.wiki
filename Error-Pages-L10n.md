<!-- From the androidcomponents_strings.xml file -->
# androidcomponents_strings.xml
## mozac_browser_errorpages_page_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The default document title of an error page (i.e., the contents of the <strong>title</strong> tag).</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_page_refresh
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The button that appears at the bottom of an error page.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter a non existing URL: <a href="https://thisurldoesntexit.com/">https://thisurldoesntexit.com/</a></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>An error page should be displayed.</li>
        <li>The button at the bottom of tha paga should have the text:<br><strong>Try Again</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_generic_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of an error page shown when a website cannot be loaded for an unknown reason.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_generic_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when a website cannot be loaded for an unknown reason.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_security_ssl_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of the error page shown when a website sends back unusual and incorrect credentials for an SSL certificate.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a></li>
        <li>Press <strong>Revoked</strong></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>An error page should be displayed.</li>
        <li>The title of the page should be:<br>
        <strong>Secure Connection Failed</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_security_ssl_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when a website sends back unusual and incorrect credentials for an SSL certificate.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a></li>
        <li>Press <strong>Revoked</strong></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>An error page should be displayed.</li>
        <li>The body of the page should be:<br>
        <strong>The page you are trying to view cannot be shown because the authenticity of the received data could not be verified.<br>Please contact the website owners to inform them of this problem.</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_security_bad_cert_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of the error page shown when a website sends has an invalid or expired SSL certificate.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a></li>
        <li>Press <strong>Expired</strong></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>An error page should be displayed.</li>
        <li>The title of the page should be:<br>
        <strong>Secure Connection Failed</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_security_bad_cert_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when a website sends has an invalid or expired SSL certificate.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter the following URL: <a href="https://badssl.com/">https://badssl.com/</a></li>
        <li>Press <strong>Self-signed</strong></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>An error page should be displayed.</li>
        <li>The body of the page should be:<br>
        <strong>This could be a problem with the server’s configuration, or it could be someone trying to impersonate the server.<br>If you have connected to this server successfully in the past, the error may be temporary, and you can try again later.</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_net_interrupt_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of the error page shown when the user's network connection is interrupted while connecting to a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_net_interrupt_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when the user's network connection is interrupted while connecting to a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_net_timeout_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of the error page shown when a website takes too long to load.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_net_timeout_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when a website took long to load.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_connection_failure_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of the error page shown when a website could not be reached.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter a non existing URL: <a href="https://thisurldoesntexit.com/">https://thisurldoesntexit.com/</a></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>The title of the page should be:<br>
        <strong>Unable to connect</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_connection_failure_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when a website could not be reached.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter a non existing URL: <a href="https://thisurldoesntexit.com/">https://thisurldoesntexit.com/</a></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>An error page should be displayed.</li>
        <li>The body of the page should be:<br>
        <strong>The site could be temporarily unavailable or too busy.<br>Try again in a few moments. If you are unable to load any pages, check your device’s data or Wi-Fi connection.</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_unknown_socket_type_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of the error page shown when a website responds in an unexpected way and the browser cannot continue.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_unknown_socket_type_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when a website responds in an unexpected way and the browser cannot continue.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_redirect_loop_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of the error page shown when the browser gets stuck in an infinite loop when loading a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter a non existing URL: <a href="https://demo.cyotek.com/features/redirectloop.php">https://demo.cyotek.com/features/redirectloop.php</a></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>The title of the page should be:<br>
        <strong>The page isn’t redirecting properly</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_redirect_loop_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when the browser gets stuck in an infinite loop when loading a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter a non existing URL: <a href="https://demo.cyotek.com/features/redirectloop.php">https://demo.cyotek.com/features/redirectloop.php</a></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>An error page should be displayed.</li>
        <li>The body of the page should be:<br>
        <strong>The browser has stopped trying to retrieve the requested item. The site is redirecting the request in a way that will never complete.<br>Have you disabled or blocked cookies required by this site?<br>If accepting the site’s cookies does not resolve the problem, it is likely a server configuration issue and not your computer.</strong></li>
    </ol>
</dl>

## mozac_browser_errorpages_offline_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The document title and heading of the error page shown when a website cannot be loaded because the browser is in offline mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>

## mozac_browser_errorpages_offline_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The error message shown when a website cannot be loaded because the browser is in offline mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the URL bar.</li>
        <li>Enter a non existing URL: <a href="https://demo.cyotek.com/features/redirectloop.php">https://demo.cyotek.com/features/redirectloop.php</a></li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</strong></li>
    </ol>
</dl>