.. _doc_using_snapshots:

Using Snapshots
===============

A snapshot changes the mix while it is applied, for example to lower the music during dialogue. For general
information refer to `fmod snapshot docs`_

FMOD treats snapshots as a kind of event, so they are played and stopped like events. The difference is that a snapshot
stays applied until it is stopped.

Using an event emitter
----------------------
* Add an :ref:`FmodEventEmitter2D<class_FmodEventEmitter2D>` or :ref:`FmodEventEmitter3D<class_FmodEventEmitter3D>` to
  your scene
* Set ``event`` to a snapshot. Snapshots are listed under ``snapshot:`` in the picker
* Call or connect a signal to ``start()`` to apply the snapshot and ``stop()`` to remove it

An emitter only ever applies one instance of a snapshot:

* ``start()`` does nothing if the snapshot is already applied
* ``one_shot`` has no effect
* ``stop()`` fades the snapshot out if ``allow_fadeout`` is on
* Changing ``event`` or removing the emitter from the scene also stops the snapshot

Using code
----------
Use the ``FmodSnapshot`` hint to pick a snapshot in the inspector. ``FmodEvent`` only lists events, and
``FmodEventOrSnapshot`` lists both.

.. tabs::
 .. code-tab:: gdscript

    # dialogue_mix can also be a string
    @export_custom(PROPERTY_HINT_NONE, "FmodSnapshot")
    var dialogue_mix : Vector4i
    var snapshot : int

    func start_dialogue() -> void:
        snapshot = FmodAudioServer.create_instance(dialogue_mix)
        StudioEventInstance.start(snapshot)

    func end_dialogue() -> void:
        StudioEventInstance.stop(snapshot, Fmod.FMOD_STUDIO_STOP_ALLOWFADEOUT)
        StudioEventInstance.release(snapshot)

 .. code-tab:: csharp

    // DialogueMix can also be a string
    [Export(PropertyHint.None, "FmodSnapshot")]
    public Vector4I DialogueMix;
    private FMOD.Studio.EventInstance snapshot;

    void StartDialogue()
    {
        FmodAudioServer.Studio.getEventByID(DialogueMix, out var description);
        description.createInstance(out snapshot);
        snapshot.start();
    }

    void EndDialogue()
    {
        snapshot.stop(FMOD.Studio.STOP_MODE.ALLOWFADEOUT);
        snapshot.release();
    }

.. note::

    The ``play_one_shot`` methods refuse snapshots with an error, because nothing could stop the snapshot afterwards.

.. _fmod snapshot docs: https://www.fmod.com/docs/2.03/studio/mixing.html#snapshots
