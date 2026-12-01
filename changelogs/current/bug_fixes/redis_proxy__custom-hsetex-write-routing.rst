The Redis proxy now routes ``HSETEX`` configured through ``custom_commands`` to
the primary upstream instead of treating it as a read command and routing it
to a replica.
