^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package qml6_ros2_plugin
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1.26.120 (2026-12-02)
---------------------
* Add publisher shutdown and retry to enable message type changes. (`#64 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/64>`_)
  * Fix crash when advertising new publisher on same topic with differing type.
  * Update isAdvertised when shutdown clears publisher.
* [Backport jazzy] Added action and service server. (`#63 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/63>`_)
  * Added action and service server.
* [Backport jazzy] Added API to query Node Graph (`#60 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/60>`_)
  * Added API to query Node Graph (`#59 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/59>`_)
  * Added node graph api to query the graph (publishers, subscriptions, ...).
  * Updated xmllint command to fix dropped http support.
  * Improved test robustness.
  E.g. if action server is to quick to accept and already executes and for zenoh rclcpp shutdowns for clean exits.
  * Added test QtQml.Models dependency.
* Added getResource method to AmentIndex. (`#56 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/56>`_) (`#57 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/57>`_)
* Contributors: Stefan Fabian

1.26.41 (2026-04-18)
--------------------
* [Backport jazzy] Subscription: Only reset message when topic or messageType is changed. (`#54 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/54>`_)
  Also improved locking behavior when processing messages to prevent new possible deadlock if topic is changed in message changed callback.
* Contributors: Stefan Fabian

1.26.40 (2026-04-17)
--------------------
* Added bandwidth and frequency to Subscription. (`#50 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/50>`_)
  * Added bandwidth and frequency to Subscription. Refactored logic for computation affecting TfBuffer as well.
* Ensure tf transform is always updated when target or source frame changes.
* [Backport jazzy] Added TfBuffer element with namespaced tf support (`#42 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/42>`_)  (`#44 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/44>`_)
  * Added TfBuffer element with namespaced tf support (`#42 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/42>`_)
  * Added TfBuffer to be able to get transforms from namespaced tf and additional information such as frame info.
* Improved robustness of image transport property change handling. (`#38 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/38>`_)
  * Improved robustness of image transport property change handling.
  Properly reset old properties when topic or transport is changed.
  * Fix no image timer not being started if subscription was reset.
* Small documentation fixes.
* Contributors: Stefan Fabian

1.26.31 (2026-03-18)
--------------------
* Added missing build export depends.
* Contributors: Stefan Fabian

1.26.30 (2026-03-09)
--------------------
* Fix yaml conversion not handling QJSValue correctly.
* Updated documentation.
* Fix BGR color swap and added support for NV21. (`#18 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/18>`_)
  * Fix BGR color swap and added support for NV21.
* Use a symlink instead of installing twice. (`#14 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/14>`_)
  * Use a symlink instead of installing twice.
  This fixes issues where an application may link against both files through plugins which separates the singletons as they exist per inode and creates complex issues.
* Don't pass QJSValue between threads (`#9 <https://github.com/StefanFabian/qml6_ros2_plugin/issues/9>`_)
  * Move all QJSValue to data structures and only pass id for retrieval to fix threading segmentation faults.
  Also fixes check service ready being called while object is already destructed.
  * Fixed deprecation of ament_index_cpp methods.  Change ament_index_cpp method based on available version.
* Added funding details.
* Contributors: Stefan Fabian

1.26.10 (2026-01-08)
--------------------
* Fixed segfault if Service or ActionClient are no longer associated with qjsEngine when callback is invoked.
* Improved image conversion to also deal with infinite values in depth images.
* Fixed crash when ServiceClient is processing request while client is destroyed.
  Use QPointer for callbacks to prevent crashes due to the object being destroyed while an asynchronous operation is still in progress.
* Contributors: Stefan Fabian

1.25.121 (2025-12-12)
---------------------
* Added encoding information to ImageTransportSubscription and fixed conversion from float to Y16.
  In accordance with depth image standards in ROS 16UC1 is interpreted as mm whereas float is in m. The conversion now respects that.
* Contributors: Stefan Fabian

1.25.120 (2025-12-08)
---------------------
* Initial release.
* Contributors: Stefan Fabian
