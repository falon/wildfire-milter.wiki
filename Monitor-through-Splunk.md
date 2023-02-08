An example dashboard to monitor the milter.

```
<form theme="light">
  <label>WildFire Milter</label>
  <description>WildFire Milter Control Room</description>
  <search id="milteraction">
    <query>sourcetype="wildfiremilter_syslog" action=milter.* | timechart span=30m count by action</query>
    <earliest>$interval.earliest$</earliest>
    <latest>$interval.latest$</latest>
    <refresh>$refresh$</refresh>
    <refreshType>delay</refreshType>
  </search>
  <init>
    <unset token="erroraction"></unset>
    <unset token="submit_detail"></unset>
    <set token="show_service">true</set>
  </init>
  <fieldset submitButton="false" autoRun="false">
    <input type="time" token="interval" searchWhenChanged="true">
      <label>Select a time range</label>
      <change>
        <condition>
          <unset token="erroraction"></unset>
          <unset token="submit_detail"></unset>
          <eval token="today">strftime(now(),"%A, %e %B %Y")</eval>
        </condition>
      </change>
      <default>
        <earliest>@d</earliest>
        <latest>now</latest>
      </default>
    </input>
    <input type="dropdown" token="type" searchWhenChanged="true">
      <label>Monitoring type</label>
      <choice value="service">service</choice>
      <choice value="system">system</choice>
      <default>service</default>
      <change>
        <condition value="service">
          <set token="show_service">true</set>
          <unset token="submit_detail"></unset>
        </condition>
        <condition value="system">
          <unset token="show_service"></unset>
          <unset token="submit_detail"></unset>
        </condition>
      </change>
    </input>
    <input type="dropdown" token="refresh" searchWhenChanged="true">
      <label>Refresh</label>
      <choice value="10m">Every 10m</choice>
      <choice value="30m">Every 30m</choice>
      <choice value="1h">Every hour</choice>
      <default>1h</default>
      <change>
        <condition>
          <unset token="submit_detail"></unset>
        </condition>
      </change>
    </input>
  </fieldset>
  <row depends="$today$, $show_service$">
    <panel>
      <title>Milter Action</title>
      <single>
        <title>Trend by action</title>
        <search base="milteraction"></search>
        <option name="colorBy">trend</option>
        <option name="colorMode">block</option>
        <option name="drilldown">none</option>
        <option name="height">375</option>
        <option name="numberPrecision">0</option>
        <option name="rangeColors">["0x53a051","0x0877a6","0xf8be34","0xf1813f","0xdc4e41"]</option>
        <option name="rangeValues">[0,30,70,100]</option>
        <option name="refresh.display">preview</option>
        <option name="showSparkline">1</option>
        <option name="showTrendIndicator">1</option>
        <option name="trellis.enabled">1</option>
        <option name="trellis.scales.shared">1</option>
        <option name="trellis.size">large</option>
        <option name="trendColorInterpretation">inverse</option>
        <option name="trendDisplayMode">percent</option>
        <option name="trendInterval">auto</option>
        <option name="underLabel">last 30 minutes value</option>
        <option name="unitPosition">after</option>
        <option name="useColors">1</option>
        <option name="useThousandSeparators">0</option>
      </single>
      <chart>
        <title>Milter action trend over time</title>
        <search base="milteraction"></search>
        <option name="charting.axisY2.enabled">1</option>
        <option name="charting.chart">area</option>
        <option name="charting.chart.overlayFields">milter.accept</option>
        <option name="charting.drilldown">none</option>
        <option name="charting.layout.splitSeries">0</option>
        <option name="charting.layout.splitSeries.allowIndependentYRanges">1</option>
        <option name="charting.legend.mode">seriesCompare</option>
        <option name="refresh.display">preview</option>
      </chart>
      <chart>
        <title>Milter status trend over time</title>
        <search>
          <query>
            sourcetype="wildfiremilter_syslog" status=*  | timechart span=30m count by status
          </query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.axisY2.enabled">1</option>
        <option name="charting.chart">area</option>
        <option name="charting.chart.overlayFields">threat,suspicious</option>
        <option name="charting.drilldown">none</option>
        <option name="charting.layout.splitSeries">0</option>
        <option name="charting.layout.splitSeries.allowIndependentYRanges">1</option>
        <option name="charting.legend.mode">seriesCompare</option>
        <option name="refresh.display">preview</option>
      </chart>
    </panel>
  </row>
  <row depends="$today$, $show_service$">
    <panel>
      <table>
        <title>Threat details</title>
        <search>
          <query>[search sourcetype="wildfiremilter_syslog" status=threat | fields queue_id] host=*ucas
| transaction startswith=client\=  endswith="milter triggers" host queue_id
| rename opendkim_status as DKIM, opendmarc_status as DMARC, spf_status as SPF
| stats count by client client_ip from to status DKIM DMARC SPF</query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="count">10</option>
        <option name="dataOverlayMode">none</option>
        <option name="drilldown">none</option>
        <option name="refresh.display">progressbar</option>
        <option name="wrap">true</option>
      </table>
    </panel>
  </row>
  <row depends="$today$, $show_service$">
    <panel>
      <title>Errors</title>
      <table>
        <title>Click on the row for more detail about</title>
        <search>
          <query>sourcetype="wildfiremilter_syslog" error=* OR (action=kill AND last_queueid!="None")
                  | top countfield=error showperc=f action</query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="count">10</option>
        <option name="drilldown">cell</option>
        <option name="refresh.display">progressbar</option>
        <drilldown>
          <set token="erroraction">$click.value$</set>
        </drilldown>
      </table>
    </panel>
    <panel depends="$erroraction$, $show_service$">
      <title>Errors</title>
      <table>
        <title>Errors details</title>
        <search>
          <query>sourcetype="wildfiremilter_syslog" (error=* OR (rss&gt;0 AND last_queueid!="None")) action=$erroraction$
                  | eval error=if(rss&gt;0, detail, error)
                  | eval error=if(like(error, "%is encrypted, password required for extraction"), "password encrypted", error)
                  | top  showperc=f error</query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="count">10</option>
        <option name="drilldown">none</option>
        <option name="refresh.display">progressbar</option>
      </table>
    </panel>
  </row>
  <row depends="$today$, $show_service$">
    <panel>
      <title>Wildfire Usage Type</title>
      <chart>
        <title>Wildfire Submit</title>
        <search>
          <query>[search sourcetype="wildfiremilter_syslog" action=wildfire_submit result=success | fields host queue_id name]
| transaction startswith=action=analyze endswith=action=wildfire_submit queue_id milter_id
| chart count by detected_type</query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.chart">pie</option>
        <option name="charting.drilldown">none</option>
        <option name="height">500</option>
      </chart>
    </panel>
    <panel>
      <title>Wildfire Usage Type</title>
      <chart>
        <title>Wildfire Call</title>
        <search>
          <query>sourcetype="wildfiremilter_syslog" action=redis_get
                  | eval value=if(value=="None", "Wildfire call", "Redis call")
                  | chart count by value</query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.chart">pie</option>
        <option name="charting.drilldown">none</option>
        <option name="height">500</option>
      </chart>
    </panel>
  </row>
  <row depends="$today$, $show_service$">
    <panel>
      <html>
     <h2>WildFire API <b>Daily</b> License Usage for today $today$</h2>
    </html>
    </panel>
  </row>
  <row depends="$today$, $show_service$">
    <panel>
      <chart>
        <title>Verdict call</title>
        <search>
          <query>sourcetype="wildfiremilter_syslog" action="wildfire*get" result=success
| chart count | gauge count 0 3000 5000 7000 10000</query>
          <earliest>@d</earliest>
          <latest>now</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.chart">markerGauge</option>
        <option name="refresh.display">progressbar</option>
        <option name="charting.chart.showValue">true</option>
      </chart>
    </panel>
    <panel>
      <chart>
        <title>Submit call</title>
        <search>
          <query>sourcetype="wildfiremilter_syslog" action="wildfire_submit" result=success
| chart count | gauge count 0 300 500 700 1000</query>
          <earliest>@d</earliest>
          <latest>now</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.chart">markerGauge</option>
        <option name="refresh.display">progressbar</option>
        <option name="charting.chart.showValue">true</option>
      </chart>
    </panel>
    <panel>
      <chart>
        <title>Max Size submit</title>
        <search>
          <query>sourcetype="wildfiremilter_syslog" action="wildfire_submit" result=success
| chart eval(round(max(size)/(1024*1024),0)) as "MAX Submitted size (MB)" | gauge "MAX Submitted size (MB)" 0 30 50 70 100</query>
          <earliest>@d</earliest>
          <latest>now</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.chart">markerGauge</option>
        <option name="refresh.display">progressbar</option>
        <option name="charting.chart.showValue">true</option>
      </chart>
    </panel>
  </row>
  <row depends="$today$, $show_service$">
    <panel>
      <title>Submit license violation during  $violint_label$.</title>
      <input type="dropdown" token="violint">
        <label>Period</label>
        <choice value="-1d@d">yesterday</choice>
        <choice value="-5d@d">last 5 days</choice>
        <choice value="-10d@d">last 10 days</choice>
        <choice value="-15d@d">last 15 days</choice>
        <choice value="-30d@d">last 30 days</choice>
        <choice value="-1month@d">last month</choice>
        <default>-5d@d</default>
        <change>
          <!-- use predefined input tokens to set -->
          <!-- tokens for the selected label -->
          <set token="violint_label">$label$</set>
        </change>
      </input>
      <chart>
        <title>Click on the chart for more detail</title>
        <search>
          <query>sourcetype="wildfiremilter_syslog" action="wildfire_submit" result=fail error="HTTP Error 419: Quota Exceeded" | timechart span=1d count AS violation</query>
          <earliest>$violint$</earliest>
          <latest>@d</latest>
        </search>
        <option name="charting.chart">column</option>
        <option name="charting.chart.showValue">1</option>
        <option name="height">300</option>
        <option name="refresh.display">progressbar</option>
        <drilldown>
          <set token="submit_detail">true</set>
          <set token="fail_earliest">$earliest$</set>
          <set token="fail_latest">$latest$</set>
        </drilldown>
      </chart>
    </panel>
    <panel depends="$submit_detail$">
      <title>Submit trend and problem in selected interval.</title>
      <chart>
        <search>
          <query>sourcetype="wildfiremilter_syslog" action="wildfire_submit"
                | where result=="success" OR result=="already" OR (result=="fail" AND error=="HTTP Error 419: Quota Exceeded")
                | timechart count by result</query>
          <earliest>$fail_earliest$</earliest>
          <latest>$fail_latest$</latest>
        </search>
        <option name="charting.chart">area</option>
        <option name="charting.chart.showValue">1</option>
        <option name="charting.chart.stackMode">default</option>
        <option name="charting.drilldown">all</option>
        <option name="charting.legend.mode">seriesCompare</option>
        <option name="height">370</option>
        <option name="refresh.display">progressbar</option>
      </chart>
    </panel>
  </row>
  <row depends="$today$" rejects="$show_service$">
    <panel>
      <title>Is currently running?</title>
      <single>
        <search>
          <query>| mstats min(_value) as value where index=telegraf metric_name=procstat_lookup.running host="av-0*.csi.it" by systemd_unit host span=1s
| chart min(value) by host</query>
          <earliest>-20m@m</earliest>
          <latest>now</latest>
          <refresh>10m</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="colorMode">block</option>
        <option name="drilldown">none</option>
        <option name="height">375</option>
        <option name="rangeColors">["0xdc4e41","0x53a051"]</option>
        <option name="rangeValues">[0]</option>
        <option name="refresh.display">progressbar</option>
        <option name="trellis.enabled">1</option>
        <option name="trellis.size">large</option>
        <option name="useColors">1</option>
        <option name="useThousandSeparators">0</option>
      </single>
    </panel>
  </row>
  <row depends="$today$" rejects="$show_service$">
    <panel>
      <title>CPU usage</title>
      <chart>
        <title>max cpu %</title>
        <search>
          <query>| mstats max(_value) as value where index=telegraf metric_name=procstat.cpu_usage host="av-0*.csi.it" by process_name host span=1s
| where process_name=="python3"
| timechart useother=f limit=20 span=10m max(value) AS "cpu %" by host</query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.axisTitleX.visibility">visible</option>
        <option name="charting.axisTitleY.visibility">visible</option>
        <option name="charting.axisTitleY2.visibility">visible</option>
        <option name="charting.chart">area</option>
        <option name="charting.drilldown">all</option>
        <option name="charting.legend.mode">seriesCompare</option>
        <option name="charting.legend.placement">right</option>
        <option name="height">300</option>
        <option name="refresh.display">progressbar</option>
        <option name="trellis.enabled">0</option>
        <option name="trellis.size">large</option>
      </chart>
    </panel>
    <panel>
      <title>Threads</title>
      <chart>
        <title>Number of concurrent threads (clients connections)</title>
        <search>
          <query>| mstats avg(_value) as value where index=telegraf metric_name=procstat.num_threads host="av-0*.csi.it" by process_name host span=1s
                 | where process_name=="python3"
                 | timechart useother=f limit=20 span=10m max(value) AS "num thread" by host</query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.axisTitleX.visibility">visible</option>
        <option name="charting.axisTitleY.visibility">visible</option>
        <option name="charting.axisTitleY2.visibility">visible</option>
        <option name="charting.chart">area</option>
        <option name="charting.drilldown">all</option>
        <option name="charting.legend.mode">seriesCompare</option>
        <option name="charting.legend.placement">right</option>
        <option name="height">300</option>
        <option name="refresh.display">progressbar</option>
        <option name="trellis.enabled">0</option>
        <option name="trellis.size">large</option>
      </chart>
    </panel>
  </row>
  <row depends="$today$" rejects="$show_service$">
    <panel>
      <title>MEMORY usage</title>
      <chart>
        <title>Resident RAM in GiB</title>
        <search>
          <query>| mstats max(_value) as value where index=telegraf metric_name=procstat.memory_rss host="av-0*.csi.it" by process_name host span=1s
| where process_name=="python3"
| timechart useother=f limit=20 span=10m eval(round((max(value)/1073741824),2)) AS "memory_rss" by host
| eval threshold = 3</query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.axisTitleX.visibility">visible</option>
        <option name="charting.axisTitleY.visibility">visible</option>
        <option name="charting.axisTitleY2.visibility">visible</option>
        <option name="charting.axisY.abbreviation">auto</option>
        <option name="charting.axisY2.enabled">0</option>
        <option name="charting.chart">area</option>
        <option name="charting.chart.overlayFields">threshold</option>
        <option name="charting.drilldown">all</option>
        <option name="charting.legend.mode">seriesCompare</option>
        <option name="charting.legend.placement">none</option>
        <option name="height">460</option>
        <option name="refresh.display">progressbar</option>
        <option name="trellis.enabled">0</option>
        <option name="trellis.size">large</option>
        <option name="charting.fieldDashStyles">{"threshold":"shortDash"}</option>
      </chart>
      <chart>
        <title>Virtual RAM in GiB</title>
        <search>
          <query>| mstats max(_value) as value where index=telegraf metric_name=procstat.memory_vms host="av-0*.csi.it" by process_name host span=1s
| where process_name=="python3"
| timechart useother=f limit=20 span=10m eval(round((max(value)/1073741824),2)) AS "memory_vms" by host
          </query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.axisTitleX.visibility">visible</option>
        <option name="charting.axisTitleY.visibility">visible</option>
        <option name="charting.axisTitleY2.visibility">visible</option>
        <option name="charting.axisY.abbreviation">auto</option>
        <option name="charting.axisY2.enabled">0</option>
        <option name="charting.chart">area</option>
        <option name="charting.drilldown">all</option>
        <option name="charting.legend.mode">seriesCompare</option>
        <option name="charting.legend.placement">none</option>
        <option name="height">460</option>
        <option name="refresh.display">progressbar</option>
        <option name="trellis.enabled">0</option>
        <option name="trellis.size">large</option>
        <option name="charting.fieldDashStyles">{"threshold":"shortDash"}</option>
      </chart>
      <chart>
        <title>Swap RAM in MiB (unavailable for BUG #3606 in Telegraf procstat plugin)</title>
        <search>
          <query>| mstats max(_value) as value where index=telegraf metric_name=procstat.memory_swap host="av-0*.csi.it" by process_name host span=1s
| where process_name=="python3"
| timechart useother=f limit=20 span=10m eval(round((max(value)/1048576),2)) AS "memory_swap" by host
          </query>
          <earliest>$interval.earliest$</earliest>
          <latest>$interval.latest$</latest>
          <refresh>$refresh$</refresh>
          <refreshType>delay</refreshType>
        </search>
        <option name="charting.axisTitleX.visibility">visible</option>
        <option name="charting.axisTitleY.visibility">visible</option>
        <option name="charting.axisTitleY2.visibility">visible</option>
        <option name="charting.axisY.abbreviation">auto</option>
        <option name="charting.axisY2.enabled">0</option>
        <option name="charting.chart">area</option>
        <option name="charting.drilldown">all</option>
        <option name="charting.fieldDashStyles">{"threshold":"shortDash"}</option>
        <option name="charting.legend.mode">seriesCompare</option>
        <option name="charting.legend.placement">none</option>
        <option name="height">460</option>
        <option name="refresh.display">progressbar</option>
        <option name="trellis.enabled">0</option>
        <option name="trellis.size">large</option>
      </chart>
    </panel>
  </row>
</form>
```
where:
* index=telegraf is the metric index
* host="av-0*.csi.it" are the hosts where the milter runs
* host=*ucas are the hosts where the Postfix calling the milter run

The wildfire-milter sourcetype is

```
[wildfiremilter_syslog]
EXTRACT-to-domain = to\=\<[\w\.\+\-\=]+@(?<todom>[^\>]*)\>
EXTRACT-queue_id,opendkim_status = ^[^\n]*opendkim\[\d+\]:\s+(?P<queue_id>[^:]+):\s+(?!not authenticated)(?!.*not internal$)(?P<opendkim_status>.+)
EXTRACT-queue_id,opendmarc_domain,opendmarc_status = ^[^\n]*opendmarc\[\d+\]:\s+(?!implicit authentication)(?P<queue_id>[^:]+):\s+(?!overriding)(?!SPF\s*\((mailfrom|helo)\):)(?P<opendmarc_domain>\S+)\s+(?P<opendmarc_status>\S+)
EXTRACT-spf_status,spf_identity,spf_client,spf_helo,spf_from,spf_to = ^[^\n]*policyd-spf\[\d+\]:\s+(?P<spf_status>[^:]+);\s+identity=(?P<spf_identity>.+);\s+client-ip=(?P<spf_client>.+);\s+helo=(?P<spf_helo>.+);\s+envelope-from=(?P<spf_from>.+);\s+receiver=(?P<spf_to>.+)$
EXTRACT-queue_id,spf_from,spf_status = ^[^\n]*opendmarc\[\d+\]:\s+(?P<queue_id>[^:]+):\s+SPF\s*\((?P<spf_identity>(?:mailfrom|helo))\):\s+(?P<spf_from>\S+)\s+(?P<spf_status>\S+)
LINE_BREAKER = ([\r\n]+)
MAX_TIMESTAMP_LOOKAHEAD = 128
REPORT-syslog = syslog-extractions, removedelim
SHOULD_LINEMERGE = false
TIME_FORMAT = %Y-%m-%dT%H:%M:%S.%6N%z
TRANSFORMS-host = syslog-host
TRANSFORMS-setnull = setnull
category = Email
description = Output produced by the WildFire Milter
disabled = false
pulldown_type = true
```
Metrics from milter hosts could be done by Telegraf using Splunk output:
```
[[outputs.http]]
   ## URL is the address to send metrics to
        url = "http://<Splunk host>:8090/services/collector"
        namedrop = ["redis*"]
   ## Timeout for HTTP message
   # timeout = "5s"
   ## Optional TLS Config
   # tls_ca = "/etc/telegraf/ca.pem"
   # tls_cert = "/etc/telegraf/cert.pem"
   # tls_key = "/etc/telegraf/key.pem"
   ## Use TLS but skip chain & host verification
        insecure_skip_verify = true
   ## Data format to output.
   ## Each data format has it's own unique set of configuration options, read
   ## more about them here:
   ## https://github.com/influxdata/telegraf/blob/master/docs/DATA_FORMATS_OUTPUT.md
        data_format = "splunkmetric"
   ## Provides time, index, source overrides for the HEC
        splunkmetric_hec_routing = true
   ## Additional HTTP headers
   [outputs.http.headers]
   # Should be set manually to "application/json" for json data_format
        Content-Type = "application/json"
        Authorization = "Splunk <token>"
        X-Splunk-Request-Channel = "<token>"
```

/etc/telegraf/telegraf.d/inputs_system.conf :
```
###############################################################################
#                          SYSTEM INPUT PLUGINS                               #
###############################################################################

[global_tags]
  cluster = "antivirus"

# Read metrics about cpu usage
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/cpu
[[inputs.cpu]]
  ## Whether to report per-cpu stats or not
  percpu = false
  ## Whether to report total system cpu stats or not
  totalcpu = true
  ## If true, collect raw CPU time metrics.
  collect_cpu_time = false
  ## If true, compute and report the sum of all non-idle CPU states.
  report_active = false


# Read metrics about disk usage by mount point
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/disk
[[inputs.disk]]
  ## Data collection interval for Disk input
  interval = "30m"

  ## By default stats will be gathered for all mount points.
  ## Set mount_points will restrict the stats to only the specified mount points.
  # mount_points = ["/"]

  ## Ignore mount points by filesystem type.
  ignore_fs = ["tmpfs", "devtmpfs", "devfs", "overlay", "aufs", "squashfs"]

  ## Filter metric fields
  fielddrop = ["inodes_*"]


# Read metrics about disk IO by device
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/diskio
[[inputs.diskio]]
  ## By default, telegraf will gather stats for all devices including
  ## disk partitions.
  ## Setting devices will restrict the stats to the specified devices.
  # devices = ["xvda1", "xvda2", "xvda3", "xvda5"]
  ## Uncomment the following line if you need disk serial numbers.
  # skip_serial_number = false
  #
  ## On systems which support it, device metadata can be added in the form of
  ## tags.
  ## Currently only Linux is supported via udev properties. You can view
  ## available properties for a device by running:
  ## 'udevadm info -q property -n /dev/sda'
  device_tags = ["ID_FS_TYPE", "ID_FS_USAGE", "DM_NAME"]
  #
  ## Using the same metadata source as device_tags, you can also customize the
  ## name of the device via templates.
  ## The 'name_templates' parameter is a list of templates to try and apply to
  ## the device. The template may contain variables in the form of '$PROPERTY' or
  ## '${PROPERTY}'. The first template which does not contain any variables not
  ## present for the device is used as the device name tag.
  ## The typical use case is for LVM volumes, to get the VG/LV name instead of
  ## the near-meaningless DM-0 name.
  # name_templates = ["$ID_FS_LABEL","$DM_VG_NAME/$DM_LV_NAME"]


# Get kernel statistics from /proc/stat
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/kernel
[[inputs.kernel]]
  # no configuration


# Read metrics about memory usage
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/mem
[[inputs.mem]]
  # no configuration


# Get the number of processes and group them by status
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/processes
[[inputs.processes]]
  # no configuration


# Read metrics about swap memory usage
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/swap
[[inputs.swap]]
  # no configuration


# Read metrics about system load & uptime
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/system
[[inputs.system]]
  # no configuration


# Get standard NTP query metrics, requires ntpq executable.
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/ntpq
[[inputs.ntpq]]
  ## If false, set the -n ntpq flag. Can reduce metric gather time.
  dns_lookup = false

  ## Filter metric tags
  [inputs.ntpq.tagpass]
    state_prefix = ["\\*", "o"]


# Read metrics about network interface usage
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/net
[[inputs.net]]
  ## By default, telegraf gathers stats from any up interface (excluding loopback)
  ## Setting interfaces will tell it to gather these explicit interfaces,
  ## regardless of status.
  ##
  # interfaces = ["eth0"]
  ##
  ## On linux systems telegraf also collects protocol stats.
  ## Setting ignore_protocol_stats to true will skip reporting of protocol metrics.
  ##
  # ignore_protocol_stats = false
  ##


# Read TCP metrics such as established, time wait and sockets counts.
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/net
[[inputs.netstat]]
  # no configuration


# Collect kernel snmp counters and network interface statistics
# @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/nstat
[[inputs.nstat]]
  ## file paths for proc files. If empty default paths will be used:
  ##    /proc/net/netstat, /proc/net/snmp, /proc/net/snmp6
  ## These can also be overridden with env variables, see README.
  # proc_net_netstat = "/proc/net/netstat"
  # proc_net_snmp    = "/proc/net/snmp"
  # proc_net_snmp6   = "/proc/net/snmp6"
  ## dump metrics with 0 values too
  # dump_zeros       = true

  ## Filter metric tags
  [inputs.nstat.tagpass]
    name = ["netstat"]


# # TCP or UDP 'ping' given url and collect response time in seconds
# # @see https://github.com/influxdata/telegraf/tree/master/plugins/inputs/net_response
# [[inputs.net_response]]
#   ## Protocol, must be "tcp" or "udp"
#   ## NOTE: because the "udp" protocol does not respond to requests, it requires
#   ## a send/expect string pair (see below).
#   protocol = "tcp"
#   ## Server address (default localhost)
#   address = "localhost:80"
#
#   ## Set timeout
#   # timeout = "1s"
#
#   ## Set read timeout (only used if expecting a response)
#   # read_timeout = "1s"
#
#   ## The following options are required for UDP checks. For TCP, they are
#   ## optional. The plugin will send the given string to the server and then
#   ## expect to receive the given 'expect' string back.
#   ## string sent to the server
#   # send = "ssh"
#   ## expected string in answer
#   # expect = "ssh"
#
#   ## Uncomment to remove deprecated fields
#   # fieldexclude = ["result_type", "string_found"]


# Monitor process cpu and memory usage
[[inputs.procstat]]
# #   ## PID file to monitor process
# #   pid_file = "/var/run/nginx.pid"
# #   ## executable name (ie, pgrep <exe>)
# #   # exe = "nginx"
# #   ## pattern as argument for pgrep (ie, pgrep -f <pattern>)
# #   # pattern = "nginx"
# #   ## user as argument for pgrep (ie, pgrep -u <user>)
# #   user = "root"
# #   ## Systemd unit name
        systemd_unit = "wildfire-milter.service"
# #   ## CGroup name or path
# #   # cgroup = "systemd/system.slice/nginx.service"
# #
# #   ## override for process_name
# #   ## This is optional; default is sourced from /proc/<pid>/status
# #   # process_name = "bar"
# #
# #   ## Field name prefix
# #   # prefix = ""
# #
# #   ## Add PID as a tag instead of a field; useful to differentiate between
# #   ## processes whose tags are otherwise the same.  Can create a large number
# #   ## of series, use judiciously.
# #   # pid_tag = false
# #
# #   ## Method to use when finding process IDs.  Can be one of 'pgrep', or
# #   ## 'native'.  The pgrep finder calls the pgrep executable in the PATH while
# #   ## the native finder performs the search directly in a manor dependent on the
# #   ## platform.  Default is 'pgrep'
# #   # pid_finder = "pgrep"
```
More details will be provided.