Simple Threshold Trigger
========================

.. _documentation: http://graphite.readthedocs.org/en/latest/functions.html

Let's say you measure how much free space is left on your HDD and store
this value as ``DevOps.my_server.hdd.freespace_mbytes`` in Graphite.
Maybe you want to get an email when you have less than 50 GB left (it's not
a big problem), and a Pushover notification when you have less than
1 GB left (you really need to delete something asap).

You can easily accomplish this by adding a trigger in Moira's Simple Mode:

.. image:: ../_static/simple.png
   :alt: simple trigger


Graphite Target
---------------

You can specify a single metric like we did here:
``DevOps.my_server.hdd.freespace_mbytes``.

You can also specify multiple metrics like ``DevOps.*.hdd.freespace_mbytes``.
All metrics will be monitored separately, and you will get separate
notifications for each metric.

You can even use Graphite functions like
``movingAverage(DevOps.my_server.hdd.freespace_mbytes, 10)``. Moira understands
everything that Graphite itself understands. See appropriate documentation_.

If your cluster has :ref:`grafana-explore-links` configured, use the
Grafana icon beside a target to open its query in Explore.


Thresholds
----------

In simple mode you need to at least one threshold values: WARNING and ERROR.
In our example we set both, lower values are bad, so we set warning threshold
greater than error threshold. In this case, Moira will consider any value less
than 50000 a warning and less than 1000 an error, which is what we want.
In other cases, you may need to consider large values a problem - then you
should make error threshold greater than warning and select
``Watch for value rising`` option.


.. seealso::

  You can set only one threshold. For example, you can set WARNING equal to 50000, omit ERROR and select ``Watch for value falling``.
  In this case you will receive only WARNING messages when free space goes under 50GB and never receive ERROR messages.
  You can also do vise versa: set ERROR and omit WARNING.


.. _alert-timing:

Alert Timing
------------

Use **Alert timing** in the trigger editor to ignore brief threshold
crossings or keep an alert active through a short recovery. Moira tracks
WARN and ERROR independently for each metric. All four settings take
non-negative whole seconds and default to zero (an immediate transition).

================= ========================= =============================
State             Fire after                Keep firing
================= ========================= =============================
WARN              ``warn_for``              ``warn_keep_firing_for``
ERROR             ``error_for``             ``error_keep_firing_for``
================= ========================= =============================

**Fire after** is the time the condition must hold continuously before the
state becomes active. **Keep firing** is the time the condition must stay
clear before an active state ends. If the condition returns during that
period, the alert stays active and the recovery timer resets.

For example, on a rising trigger with only an ERROR threshold, set
``error_for`` to 120 and ``error_keep_firing_for`` to 60. The metric stays
OK until it has met the error condition for two minutes. It then goes
directly to ERROR and returns to OK after a full minute below the threshold.

When both thresholds are set, time spent beyond the ERROR threshold also
counts toward WARN. A metric can therefore enter WARN while ERROR is
pending. If both states are active, ERROR takes precedence. NODATA and
EXCEPTION take effect immediately and reset the timers.


.. _trigger-team:

Team
----

If you belong to a team, you can select it in the trigger editor's **Team**
field. The trigger stores the selected team's ID in the optional ``team_id``
field. To find its triggers through the API, use
``GET /api/trigger/search?teamID=<team-id>``.


Tags
----

In Moira, you cannot subscribe to a single trigger. Instead, you should
categorize your triggers by tags and subscribe to a tag. It may look like
an overkill here, but when you have dozens of triggers, you are much better
off with tags, because you don't have to enter your contact information over
and over again. Tags also help to filter information on main screen:

.. image:: ../_static/main_screen.png
   :alt: main screen with filter

You can add as many tags as you want.


Subscriptions
-------------

Proceed to the :doc:`/user_guide/subscriptions` page to learn how to
set up a subscription to your trigger.
