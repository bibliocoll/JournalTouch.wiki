## General

The main page is *index.php* and reads the relevant journals from *input/*. Put a CSV file in here. Alternatively, set up a Google Drive Spreadsheet and read it directly from the web.
It must at least contain the journal titles and a valid ISSN; configure optional columns in the *config.php* (e.g. for filters). You can add any columns you like (extend the PHP classes).

### Configure sources for the TOCs

External (TOC) contents will be read from *index.php* with an AJAX call to *sys/ajax_toc.php*. This file outputs HTML to the caller which is ready to be inserted in *index.php*. You will need a JournalTocs API key for the query (= your JournalTocs user e-mail). Set it in *config.php*.
If you want to read from other sources, expand the handler.

By default the query goes to JournalTocs and as a fallback option, there is a query to the (experimental) CrossRef API. To change this precedence and for more details refer to the function *ajax_query_toc* in *sys/class.GetJournalToc.php*. Error handling is as follows: any network (HTTP) problems will be handled in the Javascript ajax function (jQuery "fail" event). 

Please note: while you could set up an alternative ISSN in the config.php, it is ignored by now.

## Setup configuration file

The configuration is handled in *config.php*.
Configuration parameters are grouped and will be read in the PHP classes as a multidimensional array. For details refer to the PHP documentation for parse_ini_file().

**Example 1: read all configuration variables into the construct function in some class**

        require_once('config.php');
        $this->cfg = $cfg;

**Example 2: map only some variables into the construct function in some class**

        require_once('config.php');
        $this->jt = $cfg->api->jt;

## Maintaining journal updates

The input file feeds the journal list. Be careful if you change the structure of your CSV file (you may need to reconfigure the csv group in *config.php*).

One of the not-so-trivial things is maintaining the marking of journals as "recently updated".
There is a basic experimental service that checks on new journal issues. It must be called separately (e.g. daily from a cronjob), and it works only if you have licensed access to the JournalTOCs Premium API. Put the RSS URLs in *config.php* (section updates).
Run the service *admin/services/getLatestJournals.php* (e.g. on a daily basis). It will output an array of ISSNs that are written to *input/updates.json*. Adapt it to your needs. Currently, it runs a query to JournalTocs, compares the found ISSNs with the local holdings (= your CSV), and adds it to the file with the current date if the journal is in your CSV file. The output file will be read from *sys/class.ListJournals.php* in the function ``isCurrent()`` and add a 'new' marking to the journal array (which then you can read from index.php). 

Additionally, you may want to include the JSON file to display a list of recently updated journals. The function ``getJournalUpdates()`` in *sys/class.ListJournals.php* will give you an array you can read from index.php. See the exemplary code there.

Configure the file and your custom JournalTOCs URL in *config.php*.

Please note! This service slows down the initial loading of the page if the file is too big. 

Alternatively, you could set up alerting services for yourself (e-mail, feeds...) and keep the input file up-to-date manually:
for the image slider ("Current this week") above the list or grid view ("Orbit") you will need to fill and update a special column (*config.php*-default: *date*). Fill in the current date ("YYYY-mm-dd") when a new journal issue arrives; these journals will be displayed in the slider and get a special marking (default: "new" icon).

The default setting is that you can combine the two functions (automatic comparison and manual setting).

Please note: Orbit tends to slow things a lot on mobile devices if you have lots of images (any image will be preloaded by default). To change this, either do not use Orbit, or modify its source to implenent some sort of lazy loading.

You can configure a column (default: "important") to mark important journals (fill in what you like).

For date display, you can use the timeago jQuery plugin (display timespans instead of dates). For reference, see https://github.com/rmm5t/jquery-timeago. E.g., activation for all HTML5 'time' elements with attribute 'timeago' and date in ISO 8601 timestamp happens in *js/local/conduit.js*:

                $('time.timeago').timeago();

## Cover images

If you have access to a cover service API, set the setting in *config.php* to ``true``, and configure your service in *sys/class.ListJournals.php* (``getCover()``).
By default, cover images will be loaded from *img/*, if there exists an image file named after the ISSN (e.g. *0123-4567.png*). If not, a placeholder will be used (configure in *config.php*).

All image content is preloaded from the input file. To make things load faster (e.g. on slow bandwidth), the jQuery plugin unveil.js is loaded by default. The preload image is in the *img/*-directory and is called *lazyloader.gif*. The placeholder image must be set in the *src* attribute of the journal listing. The actual cover image must be placed in the attribute *data-src*. See the listing part in index.php.
