Welcome to the kapajira wiki!

Kapajira is a simple tool, that enables filing Jira tickets based on kapacitor alerts. Here's a sample part of tick file:


    |alert()
        .id('HTTP_RESPONSE_TIME_HARD_SLA/{{ index .Tags "dc"}}/{{index .Tags "app"}}/{{ index .Tags "mesos_task_id" }}')
        .message('{{ .ID }}
    50th percentile of response time was above 2000ms for {{ index .Fields "count"}} minutes in last 5 minutes.
    https://metrics.wikia-inc.com/dashboard/db/services-resource-stats?var-endpoint={{index .Tags "metricName"}}&var-app={{index .Tags "app"}}&var-dc={{index .Tags "dc"}}')
        .crit(lambda: "count" > 4)
        .stateChangesOnly(5m)
        .levelTag('level')
        .slack()
          .channel(slack_channel)
        .pagerDuty()
          .serviceKey(pagerduty_key)
    .exec('/usr/bin/kapajira', 'example-service', 'HTTP_RESPONSE_TIME_HARD_SLA')

Note the exec command which executes the kapajira script. Also for customizing the Jira tickets we pass on the service name and alert name. The content of /usr/bin/kapajira in our case is as follows:

    #!/bin/bash
    destination_dir/env/bin/python destination_dir/kapajira/bin/on_alert.py <&0

So whenever a kapacitor alert is triggered, the exec command starts kapajira script, passing on service name, alert name and the content of the whole alert (via stdin). Kapajira then parses the alert data and files a Jira ticket.

Note that to function properly, the config.py file needs to be adjusted and set to your local Jira settings.