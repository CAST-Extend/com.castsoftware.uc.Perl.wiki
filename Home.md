<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <meta http-equiv="content-type" content="text/html;
      charset=windows-1252">
  </head>
  <body>
    <p> <ac:structured-macro
        ac:macro-id="54151194-9d41-4fff-93de-f7bdc58a52d1" ac:name="toc"
        ac:schema-version="1"> </ac:structured-macro></p>
    <p>&nbsp;</p>
    <div class="view">
      <div class="wiki-content group">
        <p> <strong>Target audience: </strong>AI Admins who need to
          analyze applications which contain Perl scripts.</p>
        <h1>1. Description</h1>
        <p>This extension provides support for analyzing Perl source
          code.<br>
        </p>
        <h2>1.1 In what situation should you install this extension?</h2>
        <p>Perl extension provides support for analyzing Perl source
          code. If your application has Perl source code, you should
          install this extension.<br>
        </p>
        <h1 class="pagetitle with-breadcrumbs"> <span
            class="with-breadcrumbs">2. CAST AIP compatibility</span> </h1>
        <table class="wrapped">
          <tbody>
            <tr>
              <th>
                <div class="tablesorter-header-inner">CAST AIP release</div>
              </th>
              <th>
                <div class="tablesorter-header-inner">Supported</div>
              </th>
            </tr>
            <tr>
              <td colspan="1">8.x</td>
              <td colspan="1"> <ac:emoticon ac:name="tick"> </ac:emoticon><br>
              </td>
            </tr>
          </tbody>
        </table>
        <h1>3. Prerequisites</h1>
        <p>Installation of compatible CAST AIP release (see <a
            href="#1._Description">CAST AIP Compatibility</a>)<br>
        </p>
        <h1> 4. Installation instructions </h1>
        <p> <span>Perl extension has standard installation as described
            in CAST documentation under <a
              href="https://doc.castsoftware.com/display/EXTEND/Install+an+extension">"Install
              an Extension"</a><br>
          </span> </p>
        <h1>5. Packaging, delivering and analyzing your source code</h1>
        <p>Perl extension does not have DMT discoverer. That necessitate
          that once code is delivered using DMT, analysis unit for Perl
          is created manually.<br>
        </p>
        <h1>6. What results can you expect?</h1>
        <p> <span>Once the analysis/snapshot generation has completed,
            you can view the results in standard fashion. The
            following&nbsp;</span> <strong>objects</strong> <span>,&nbsp;</span>
          <strong>links</strong> <span>will be displayed in CAST
            Enlighten. You can view Quality Rules results in dashboard
            after snapshot.</span> </p>
        <h2>6.1 Objects</h2>
        <table class="wrapped" width="615" height="378" >
          <tbody>
            <tr>
              <th>Icon</th>
              <th width="500">Description</th>
              <td width="1000" valign="top"><b>Details</b><br>
              </td>
            </tr>
            <tr>
              <td>
                <div class="content-wrapper"> <ac:image> <ri:attachment
                      ri:filename="image2015-11-23 11:1:22.png"> </ri:attachment></ac:image>
                </div>
                <br>
              </td>
              <td width="500">Perl Program</td>
              <td width="1000" valign="top">Perl program represents each
                .pl file.<br>
              </td>
            </tr>
            <tr>
              <td>
                <div class="content-wrapper"> <ac:image> <ri:attachment
                      ri:filename="image2015-11-23 11:1:40.png"> </ri:attachment></ac:image>
                </div>
                <br>
              </td>
              <td width="500">
                <p>Perl Project</p>
              </td>
              <td width="1000" valign="top">Perl Project<br>
              </td>
            </tr>
            <tr>
              <td colspan="1">
                <div class="content-wrapper"> <ac:image> <ri:attachment
                      ri:filename="image2015-11-23 11:2:4.png"> </ri:attachment></ac:image>
                </div>
                <br>
              </td>
              <td colspan="1" width="500">Perl Subroutine</td>
              <td width="1000" valign="top">Perl subroutine that is not
                inside Perl package\class<br>
              </td>
            </tr>
            <tr>
              <td valign="top"><br>
              </td>
              <td width="500" valign="top">Perl Package\Class <br>
              </td>
              <td width="1000" valign="top">Perl Package (class)<br>
              </td>
            </tr>
            <tr>
              <td valign="top"><br>
              </td>
              <td width="500" valign="top">Perl Package Method<br>
              </td>
              <td width="1000" valign="top">Perl subroutine that is
                inside Perl package (class)<br>
              </td>
            </tr>
            <tr>
              <td valign="top"><br>
              </td>
              <td width="500" valign="top">Perl Package Constructor<br>
              </td>
              <td width="1000" valign="top">Perl Package (class)
                constructor - subroutine with name "new".<br>
              </td>
            </tr>
            <tr>
              <td valign="top"><br>
              </td>
              <td width="500" valign="top">Perl Library<br>
              </td>
              <td width="1000" valign="top">Perl Library represents each
                .pm file.<br>
              </td>
            </tr>
            <tr>
              <td valign="top"><br>
              </td>
              <td width="500" valign="top">Perl CGI Program<br>
              </td>
              <td width="1000" valign="top">Perl CGI program represents
                .cgi file with first line as shebang indicating that it
                is meant for Perl interpreter. <br>
              </td>
            </tr>
          </tbody>
        </table>
        <p></p>
        <h2>6.2 Links</h2>
        <table class="wrapped" >
          <tbody>
            <tr>
              <th> <span style="color: rgb(0,0,0);">Source</span> </th>
              <th>Link type</th>
              <th>Target</th>
            </tr>
            <tr>
              <td>Perl Program</td>
              <td>Call</td>
              <td>Programs</td>
            </tr>
            <tr>
              <td>Perl Subroutine\Package Method\Package Constructor<br>
              </td>
              <td> <span>Call (Perform)</span> </td>
              <td>Perl Subroutine\Package Method\Package Constructor</td>
            </tr>
            <tr>
              <td>Perl Program</td>
              <td> <span>Call (Perform)</span> </td>
              <td>Perl Subroutine</td>
            </tr>
            <tr>
              <td valign="top">All Types<br>
              </td>
              <td valign="top">Include<br>
              </td>
              <td valign="top">Perl Program\Library<br>
              </td>
            </tr>
          </tbody>
        </table>
        <p>&nbsp;<br>
          Note: Call (Perform) links are created based on include links
          i.e. objects are linked from Perl Library\Program\CGI
          program\Package (class) which are included using Perl specific
          include syntax (use, require) </p>
        <h2>6.3 Quality Rules</h2>
        <ul>
        </ul>
        <br>
        <table cellspacing="2" cellpadding="2" >
          <tbody>
            <tr align="center">
              <td width="100" valign="top" align="center"><b>ID</b><br>
              </td>
              <td valign="top"><b>QR Title</b><br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350120<br>
              </td>
              <td valign="top">Perl: Avoid Subroutines with a high
                Fan-out<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350122<br>
              </td>
              <td valign="top">Perl: Avoid Subroutines with a high
                Fan-in<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350124<br>
              </td>
              <td valign="top">Perl: Avoid Package Methods with a high
                Fan-out<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350126<br>
              </td>
              <td valign="top">Perl: Avoid Package Methods with a high
                Fan-in<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350128<br>
              </td>
              <td valign="top">Perl: Avoid Programs with a high Fan-out<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350130<br>
              </td>
              <td valign="top">Perl: Avoid Programs with a high Fan-in<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350160<br>
              </td>
              <td valign="top">Perl: Avoid Too Many Copy Pasted
                Artifacts<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350180<br>
              </td>
              <td valign="top">Perl: Avoid Programs with high Cyclomatic
                Complexity<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350182<br>
              </td>
              <td valign="top">Perl: Avoid Package Methods with high
                Cyclomatic Complexity<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350184<br>
              </td>
              <td valign="top">Perl: Avoid Subroutines with high
                Cyclomatic Complexity<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350320<br>
              </td>
              <td valign="top">Perl: Avoid unreferenced Programs<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350322<br>
              </td>
              <td valign="top">Perl: Avoid unreferenced Package Methods<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350324<br>
              </td>
              <td valign="top">Perl: Avoid unreferenced Subroutine<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350380<br>
              </td>
              <td valign="top">Perl: Naming convention on Program<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350382<br>
              </td>
              <td valign="top">Perl: Naming convention on Function<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350384<br>
              </td>
              <td valign="top">Perl: Naming convention on Subroutine<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350420<br>
              </td>
              <td valign="top">Perl: Avoid code lines longer than 80
                characters in Programs<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350422<br>
              </td>
              <td valign="top">Perl: Avoid code lines longer than 80
                characters in Package Methods<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350424<br>
              </td>
              <td valign="top">Perl: Avoid code lines longer than 80
                characters in Subroutines<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350440<br>
              </td>
              <td valign="top">Perl: Avoid undocumented Programs<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350442<br>
              </td>
              <td valign="top">Perl: Avoid Programs with a low
                comment/code ratio<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350444<br>
              </td>
              <td valign="top">Perl: Avoid undocumented Package Methods<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350446<br>
              </td>
              <td valign="top">Perl: Avoid Package Methods with a low
                comment/code ratio<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350448<br>
              </td>
              <td valign="top">Perl: Avoid undocumented Subroutines<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350450<br>
              </td>
              <td valign="top">Perl: Avoid Subroutines with a low
                comment/code ratio<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350860<br>
              </td>
              <td valign="top">Perl: Avoid too many Package Methods in a
                single Package\Class<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350862<br>
              </td>
              <td valign="top">Perl: Avoid too many Subroutine in a
                single Program<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350880<br>
              </td>
              <td valign="top">Perl: Avoid Programs with more then XX
                Lines of Code<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350882<br>
              </td>
              <td valign="top">Perl: Avoid Package Methods with more
                then XX Lines of Code<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350884<br>
              </td>
              <td valign="top">Perl: Avoid Subroutines with more then XX
                Lines of Code<br>
              </td>
            </tr>
          </tbody>
        </table>
        <ul>
          <br>
        </ul>
        <h2>6.4 Sizing Measures</h2>
        <p> </p>
        <br>
        <table cellspacing="2" cellpadding="2" >
          <tbody>
            <tr>
              <td width="100" valign="top" align="center"><b>ID</b><br>
              </td>
              <td valign="top" align="center"><b>Title</b><br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350000<br>
              </td>
              <td valign="top">Number of Perl Programs<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350002<br>
              </td>
              <td valign="top">Number of Perl Functions<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350004<br>
              </td>
              <td valign="top">Number of Perl Subroutines<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350006<br>
              </td>
              <td valign="top">Number of Perl CGI Programs<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350008<br>
              </td>
              <td valign="top">Number of Perl Libraries<br>
              </td>
            </tr>
            <tr>
              <td width="100" valign="top" align="center">2350010<br>
              </td>
              <td valign="top">Number of Perl Packages\Classes<br>
              </td>
            </tr>
          </tbody>
        </table>
        <ul>
        </ul>
        <h1>7. Known Limitations</h1>
        <p> <span>None</span> </p>
        <h1>8. Analysis strategy</h1>
        <p> <span>None</span>&nbsp; </p>
        <h1>9. Extension versioning</h1>
        <p>&nbsp;</p>
        <table class="wrapped">
          <thead> <tr>
              <th>
                <div class="tablesorter-header-inner">Version</div>
              </th>
              <th>
                <div class="tablesorter-header-inner">Date</div>
              </th>
              <th>
                <div class="tablesorter-header-inner">Key notes</div>
              </th>
            </tr>
          </thead> <tbody>
            <tr>
              <td>V1.0</td>
              <td>12-Jan-2016</td>
              <td>First release of the Field Extension</td>
            </tr>
            <tr>
              <td>1.0.0</td>
              <td>
                <div class="content-wrapper">&nbsp; <time
                    datetime="2016-02-17"><br>
                  </time></div>
              </td>
              <td>Fixed the pre-processor to be invoked automatically by
                UA framework</td>
            </tr>
            <tr>
              <td valign="top">2.0.0<br>
              </td>
              <td valign="top">2-Sept-2019<br>
              </td>
              <td valign="top"><br>
              </td>
            </tr>
          </tbody>
        </table>
        <p>&nbsp;</p>
        <p>&nbsp;</p>
      </div>
    </div>
  </body>
</html>
