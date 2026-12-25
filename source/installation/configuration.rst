Configuration
=============

By default, microservices will look for ``/etc/moira/<servicename>.yml``,
but you can change this location by passing your path as a command-line
parameter ``--config``.

**Important**: Incorrect configuration format may cause the service to crash at startup

On this page you can find examples of configuration files
for Moira microservices.

.. _filter-configuration:

Filter
------

.. _storage-schemas.conf: http://graphite.readthedocs.io/en/latest/config-carbon.html#storage-schemas-conf

.. literalinclude:: ../../filter.example.yml
   :language: yaml

storage-schemas.conf_ is graphite carbon configuration file that
should match similarly-named file in your Graphite installation.

.. _checker-configuration:

Checker
-------

.. literalinclude:: ../../checker.example.yml
   :language: yaml

.. _graphite-remote-triggers-checker:

Remote Triggers Checker
^^^^^^^^^^^^^^^^^^^^^^^

One of Moira key feature is Graphite independance. Some Graphite queries
are *very* ineffective. Tools like Seyren_ multiply this effect every
minute making lots of ineffective queries and overloading your cluster.
Moira relies on the incoming metric stream, and has its own fast cache
for recent data.

Enabling Remote triggers Checker allows user to create triggers
that relies on Graphite Storage instead of Redis DB.

.. warning:: Use this feature with caution, because it can create an extra load on Graphite HTTP API.

.. _lazy-triggers-checker:

Lazy Triggers Checker
^^^^^^^^^^^^^^^^^^^^^^

In Moira 2.4 we add a new entity - Lazy Trigger. This is a regular trigger
but without any subscription for it. By default Moira treats any trigger
equally regardless on its subscriptions number. You can change this behaviour
using ``lazy_triggers_check_interval`` option in checker section. This can
reduce CPU usage on your server. Lazy triggers checker works if
``lazy_triggers_check_interval`` > ``check_interval``. We recommend set
it to ``10m`` (10 minutes).

.. _prometheus-remote-triggers-checker:

Prometheus Checker
^^^^^^^^^^^^^^^^^^

In Moira 2.9 Prometheus Remote metric source was added. It works like Graphite
remote metric source, but uses prometheus metrics and PromQL instead. It makes 
queries to Prometheus api or Victoria Metrics VMSelect api.

Prometheus Checker can be counfigured to use retries when trying to fetch metrics.
We recommend to use 3 retries with the retry timeout of `10s`.

.. _notifier-configuration:

Notifier
--------

.. literalinclude:: ../../notifier.example.yml
   :language: yaml

.. _slack-icons:

Slack icons
^^^^^^^^^^^

.. image:: ../_static/slack-state-emoji.png
   :alt: State-specific emoji
   :width: 534
   :height: 226

By default Slack sender won't change default icon configured for your bot.
To use state-specific icons in notifications:

.. image:: ../_static/slack-emoji.png
   :alt: Add custom emoji

- Download and unzip `notification icons <https://github.com/moira-alert/doc/blob/master/notification-icons.zip>`_
- Add icons from ``..icons/slack`` directory as custom emojis according to their filenames to `Slack <https://get.slack.help/hc/en-us/articles/206870177-Add-custom-emoji>`_
- Set ``use_emoji`` to ``true`` for Slack sender section in
  notifier configuration file

Email Template
^^^^^^^^^^^^^^

By default mail sender will use 'Fancy' template:

.. image:: ../_static/fancy-email-template.png
   :alt: Fancy email template
   :width: 400

Self State Monitor
^^^^^^^^^^^^^^^^^^

If self state monitor is enabled, Moira will periodically check the Redis
connection, the number of incoming metrics in the Moira-Filter and
the number of triggers to be checked by Moira-Checker.

See :doc:`../user_guide/selfstate` for more details.

.. _api-and-web-config:

API and Web
-----------

.. literalinclude:: ../../api.example.yml
   :language: yaml

Web contact fields:

- **type** (any uniq string) *required* — contact type: pushover, slack, mail,
  script, telegram, twilio sms, twilio voice, etc.;
- **label** *required* — contact label type. Uses in add/edit
  contact form in select control;
- **validation** — regular expression for user contact,
  uses for validation in add/edit contact form;
- **placeholder** — hint shown in input field;
- **help** — help text in Markdown_ markup;

.. image:: ../_static/web-ui-example.png
   :alt: WEB UI example
   :width: 575

.. _grafana-explore-links:

Grafana Explore Links
^^^^^^^^^^^^^^^^^^^^^

To let users open a trigger target in Grafana Explore, set both
``grafana_url`` (the Grafana base URL) and ``grafana_datasource_id``
(the data source UID in Grafana) in ``api.yml``. Set them under ``local``
for local Graphite or on the corresponding entry in ``graphite_remote``
or ``prometheus_remote``, as shown above. The Grafana icon beside a target
opens Explore with that cluster's data source and the target query selected.

.. _holiday-calendar-config:

Holiday Calendar
----------------

To enable :ref:`holiday muting <holiday-schedules>`, place an iCalendar
(``.ics``) file where the checker and notifier can read it. Add this
top-level section to ``checker.yml`` and ``notifier.yml`` and restart the
services to load the calendar. In ``api.yml``, set
``holiday_calendar.enabled`` to ``true`` to expose the option in the web UI.

.. code-block:: yaml

   holiday_calendar:
     enabled: true
     file: /etc/moira/holidays.ics
     exclude_summaries:
       - Working Saturday

Use explicit all-day events, one per holiday or date range. For example,
``DTSTART;VALUE=DATE:20270101`` marks January 1 as a holiday. The optional
``exclude_summaries`` list skips events whose ``SUMMARY`` exactly matches
one of the listed titles.

.. _plotting-configuration:

Plotting
--------

Both ``api.yml`` and ``notifier.yml`` accept an optional top-level ``plotting``
section that overrides the default curve color palette used by generated graphs.
The same section can be configured independently in each service:

.. code-block:: yaml

   plotting:
     palette:
       - "#89da59"
       - "#90afc5"

Colors are hex strings with or without a leading ``#``. If ``palette`` is empty
or omitted, the default palette of the selected ``light`` or ``dark`` theme is
used. The palette repeats when there are more curves than colors. A subscription
can define its own ``plotting.palette`` in the Web UI or API, which takes
precedence over the instance-wide palette. The render API also accepts a
comma-separated palette query parameter for a single request:
``GET /api/trigger/{triggerId}/render?theme=light&palette=ff0000,00ff00``.
See :ref:`subscriptions-plotting` for subscription-level settings.

Remote API
----------

By default, Web uses local API server (both containers are running on the same host).
But if you need to reconfigure Web to interact with API running on remote server then simply set container environment variable MOIRA_API_URI equal to required URI:

``MOIRA_API_URI: remoteapi.domain:8081``

.. _Markdown: https://daringfireball.net/projects/markdown/syntax
.. _Seyren: https://github.com/scobal/seyren
