<p>
  <ac:structured-macro ac:macro-id="54151194-9d41-4fff-93de-f7bdc58a52d1" ac:name="toc" ac:schema-version="1"/>
</p>
<p> </p>
<div class="view">
  <div class="wiki-content group">
    <p>
      <strong>Target audience: </strong>AI Admins who need to analyze applications which use Perl scripts.</p>
    <h1>1. Description</h1>
    <p>This extension provides support for analyzing Perl programs/files</p>
    <h2>1.1 In what situation should you install this plug-in?</h2>
    <p>The basic idea is that Cast should be able to analyze a Perl files in a application.</p>
    <h1 class="pagetitle with-breadcrumbs">
      <span class="with-breadcrumbs">2. CAST AIP compatibility</span>
    </h1>
    <p> </p>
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
          <td colspan="1">7.3.x</td>
          <td colspan="1">
            <p>
              <ac:emoticon ac:name="question"/> - To be tested</p>
          </td>
        </tr>
        <tr>
          <td colspan="1">8.x</td>
          <td colspan="1">
            <ac:emoticon ac:name="tick"/>
          </td>
        </tr>
        <tr>
          <td colspan="1">Quality Rules</td>
          <td colspan="1">
            <ac:emoticon ac:name="tick"/>
          </td>
        </tr>
      </tbody>
    </table>
    <h1>3. Prerequisites</h1>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>
            <ac:emoticon ac:name="tick"/>
          </td>
          <td>An installation of any compatible release of CAST AIP (see table above)</td>
        </tr>
        <tr>
          <td colspan="1">
            <ac:emoticon ac:name="tick"/>
          </td>
          <td colspan="1">Perl Language Interpreter like ActivePerl or Strawberry Perl</td>
        </tr>
      </tbody>
    </table>
    <h1>4. Installation instructions</h1>
    <p>
      <span>The installation instructions are the same as for every Extension that contains a UA package. No specific points</span>
    </p>
    <h1>5. Packaging, delivering and analyzing your source code</h1>
    <p>Nothing specific</p>
    <h1>6. What results can you expect?</h1>
    <p>
      <span>Once the analysis/snapshot generation has completed, you can view the results in the normal manner. The following </span>
      <strong>objects</strong>
      <span>, </span>
      <strong>links</strong>
      <span> will be displayed in CAST Enlighten - the list of Quality rules is also provide if applicable</span>
    </p>
    <h2>6.1 Objects</h2>
    <table class="wrapped">
      <tbody>
        <tr>
          <th>Icon</th>
          <th>Description</th>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-11-23 11:1:1.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">Perl Function</td>
        </tr>
        <tr>
          <td>
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-11-23 11:1:22.png"/>
              </ac:image>
            </div>
          </td>
          <td>Perl Program</td>
        </tr>
        <tr>
          <td>
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-11-23 11:1:40.png"/>
              </ac:image>
            </div>
          </td>
          <td>
            <p>Perl Project</p>
          </td>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-11-23 11:2:4.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">PerlSubroutine</td>
        </tr>
      </tbody>
    </table>
    <p>This translates to the following in CAST Enlighten:</p>
    <h2>6.2 Links</h2>
    <table class="wrapped">
      <tbody>
        <tr>
          <th>
            <span style="color: rgb(0,0,0);">Source</span>
          </th>
          <th>Link type</th>
          <th>Target</th>
          <th>Example</th>
        </tr>
        <tr>
          <td>Perl File</td>
          <td>Call(Perform Section)</td>
          <td>Perl Subroutine</td>
          <td>
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-11-24 13:56:45.png"/>
              </ac:image>
            </div>
          </td>
        </tr>
        <tr>
          <td>Perl Subroutine</td>
          <td>
            <span>Call</span>
          </td>
          <td>PL File</td>
          <td>
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-11-24 14:0:3.png"/>
              </ac:image>
            </div>
          </td>
        </tr>
        <tr>
          <td>Perl Program</td>
          <td>
            <span>Call(Perform Section)</span>
          </td>
          <td>Perl Subroutine</td>
          <td>
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-11-24 14:3:22.png"/>
              </ac:image>
            </div>
          </td>
        </tr>
      </tbody>
    </table>
    <p> </p>
    <h2>6.3 Quality Rules</h2>
    <ul>
      <li>Available List of rules - <ac:link>
          <ri:attachment ri:filename="Perl_Metrics.txt"/>
        </ac:link>
      </li>
      <li>Rule Details - <ac:link>
          <ri:attachment ri:filename="XLS2XML_MetricTree_Perl.xls"/>
        </ac:link>
      </li>
    </ul>
    <h1>7. Known Limitations</h1>
    <p>
      <span>Nothing specific</span>
    </p>
    <h1>8. Analysis strategy</h1>
    <p>
      <span>Nothing specific</span> </p>
    <h1>9. Extension versioning</h1>
    <p> </p>
    <table class="wrapped">
      <thead>
        <tr>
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
      </thead>
      <tbody>
        <tr>
          <td>V1.0</td>
          <td>12-Jan-2016</td>
          <td>First release of the Field Extension</td>
        </tr>
        <tr>
          <td>1.0.0</td>
          <td>
            <div class="content-wrapper">
              <time datetime="2016-02-17"/> </div>
          </td>
          <td>Fixed the pre-processor to be invoked automatically by UA framework</td>
        </tr>
      </tbody>
    </table>
    <p> </p>
    <p> </p>
  </div>
</div>
