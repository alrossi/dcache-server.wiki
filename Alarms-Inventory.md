**The following is a list of currently defined Alarms. For each, snippets of the code where they are raised are included for reference (line numbers of course could change).**

###    FATAL_JVM_ERROR

**`dmg.cells.nucleus.SystemCell.java`**, 351

    @Override
    public void uncaughtException(Thread t, Throwable e)
    {
        /* In case of fatal errors we shut down. The wrapper script
         * will restart the domain. Notice that there is no guarantee
         * that the fatal error will not reoccur during shutdown and
         * in that case the shutdown may fail. We may want to consider
         * refining the shutdown logic such that in recovers if the
         * fatal error reoccurs.
         */
        if (e instanceof VirtualMachineError) {
            _oomSafetyBuffer = null;
            kill();
            _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.FATAL_JVM_ERROR,
                                                    getCellDomainName(),
                                                    getCellName()),
                       "Restarting due to fatal JVM error", e);
            return;
        }

        Throwable root = Throwables.getRootCause(e);
        if (root instanceof FileNotFoundException) {
            if (root.getMessage().contains("Too many open files")) {
                _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.OUT_OF_FILE_DESCRIPTORS,
                                                        getCellDomainName(),
                                                        getCellName()),
                           "Uncaught exception in thread " + t.getName(),
                           e);
                return;
            }
        }

        _log.error("Uncaught exception in thread " + t.getName(), e);
    }

> I am wondering if it would help if we put the log statement before kill() ...

###    DOMAIN_STARTUP_FAILURE

**`org.dcache.boot.BootLoader.java`**, 159

    private static void handleFatalError(Object message, Args args) {
        String command = args.argv(0);
        if (CMD_START.equals(command)) {
            String logMessage;

            if (message instanceof RuntimeException) {
                logMessage = "Bug found, please report the following " +
                        "information to support@dcache.org";
            } else {
                logMessage = "Failure at startup: {}";
            }

            LoggerFactory.getLogger("root")
                .error(AlarmMarkerFactory.getMarker(PredefinedAlarm.DOMAIN_STARTUP_FAILURE,
                                                    NetworkUtils.getCanonicalHostName(),
                                                    args.toString()),
                        logMessage, message);
        } else {
            if (message instanceof RuntimeException) {
                getRootCause((RuntimeException)message).printStackTrace();
            } else {
                System.err.println(message);
            }
        }

        System.exit(1);
    }

###    OUT_OF_FILE_DESCRIPTORS

**`dmg.cells.nucleus.SystemCell.java`**, 361

    @Override
    public void uncaughtException(Thread t, Throwable e)
    {
        /* In case of fatal errors we shut down. The wrapper script
         * will restart the domain. Notice that there is no guarantee
         * that the fatal error will not reoccur during shutdown and
         * in that case the shutdown may fail. We may want to consider
         * refining the shutdown logic such that in recovers if the
         * fatal error reoccurs.
         */
        if (e instanceof VirtualMachineError) {
            _oomSafetyBuffer = null;
            kill();
            _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.FATAL_JVM_ERROR,
                                                    getCellDomainName(),
                                                    getCellName()),
                       "Restarting due to fatal JVM error", e);
            return;
        }

        Throwable root = Throwables.getRootCause(e);
        if (root instanceof FileNotFoundException) {
            if (root.getMessage().contains("Too many open files")) {
                _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.OUT_OF_FILE_DESCRIPTORS,
                                                        getCellDomainName(),
                                                        getCellName()),
                           "Uncaught exception in thread " + t.getName(),
                           e);
                return;
            }
        }

        _log.error("Uncaught exception in thread " + t.getName(), e);
    }

###    LOCATION_MANAGER_FAILURE

**`dmg.cells.network.LocationManagerConnector.java`**, 115

    @Override
    public void run()
    {
        /* Thread for creating the tunnel. There is a grace period of
         * 4 to 20 seconds between connection attempts. The thread is
         * terminated by interrupting it.
         */
        Args args = getArgs();
        String name = getCellName() + "*";
        Random random = new Random();
        try {
            while (true) {
                try {
                    _retries++;

                    LocationMgrTunnel tunnel = new LocationMgrTunnel(name, connect(), args);
                    try {
                        tunnel.start().get();
                        _retries = 0;
                        setStatus("Connected");
                        getNucleus().join(tunnel.getCellName());
                    } finally {
                        try {
                            getNucleus().kill(tunnel.getCellName());
                        } catch (IllegalArgumentException ignored) {
                        }
                    }
                } catch (InterruptedIOException e) {
                    throw e;
                } catch (ExecutionException | IOException e) {
                    _log.warn(AlarmMarkerFactory.getMarker(PredefinedAlarm.LOCATION_MANAGER_FAILURE,
                                                           name,
                                                           _domain,
                                                           e.getMessage()),
                              "Failed to connect to " + _domain + ": "
                                                      + e.getMessage());
                }

                setStatus("Sleeping");
                long sleep = random.nextInt(16000) + 4000;
                _log.warn("Sleeping " + (sleep / 1000) + " seconds");
                Thread.sleep(sleep);
            }
        } catch (InterruptedIOException | InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

> Note that this is currently sent at the WARN level, so it is never going to be picked up.

###    DB_CONNECTION_FAILURE

**`org.dcache.db.AlarmEnabledDataSource.java`**, 153, 174

    @Override
    public Connection getConnection() throws SQLException {
        try {
            return delegate().getConnection();
        } catch (SQLException sql) {
            LOGGER.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.DB_CONNECTION_FAILURE,
                                                      url,
                                                      connectorName,
                                                      NetworkUtils.getCanonicalHostName()),
                         "Could not get connection to database", sql);
            throw sql;
        }
    }


    @Override
    public Connection getConnection(String username, String password)
                    throws SQLException {

        try {
            return delegate().getConnection(username, password);
        } catch (SQLException sql) {
            LOGGER.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.DB_CONNECTION_FAILURE,
                                                      url,
                                                      connectorName,
                                                      NetworkUtils.getCanonicalHostName()),
                         "Could not get connection to database", sql);
            throw sql;
        }
    }

###    HSM_SCRIPT_FAILURE

**`diskCacheV111.util.HsmRunSystem.java`**, 57

    public String execute() throws IOException, CacheException
    {
        go();
        int returnCode = getExitValue();
        try {
            switch (returnCode) {
            case 0:
                break;
            case 71:
                throw new CacheException(CacheException.HSM_DELAY_ERROR,
                                         "HSM script failed (script reported 71: "
                                         + getErrorString() + ")");
            case 72:
                throw new InProgressCacheException(72, "HSM script requested retry (script reported 72: "
                                                       + getErrorString() + ")");
            case 143:
                throw new TimeoutCacheException(
                        "HSM script was killed (script reported 143: "
                        + getErrorString() + ")");
            default:
                throw new CacheException(returnCode,
                                         "HSM script failed (script reported: "
                                         + returnCode + ": "
                                         + getErrorString());
            }
        } catch (InProgressCacheException e) {
            throw e;
        } catch (CacheException e) {
            LOGGER.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.HSM_SCRIPT_FAILURE,
                                                      NetworkUtils.getCanonicalHostName(),
                                                      storageName,
                                                      extractPossibleEnstoreIds(getErrorString())),
                                    e.getMessage());
            throw e;
        }
        return getOutputString();
    }

###    POOL_DOWN

**`diskCacheV111.poolManager.PoolManagerV5.java`**, 369

    private void runWatchdogSequence(long deathDetectedTimer)
    {
        for (String name : _selectionUnit.getDefinedPools(false)) {
            PoolSelectionUnit.SelectionPool pool = _selectionUnit.getPool(name);
            if (pool != null) {
                if (pool.getActive() > deathDetectedTimer
                    && pool.setSerialId(0L)) {
                    _requestContainer.poolStatusChanged(name, PoolStatusChangedMessage.DOWN);
                    sendPoolStatusRelay(name, PoolStatusChangedMessage.DOWN,
                                        null, 666, "DEAD");
                    _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.POOL_DOWN, name),
                               "Pool {} declared as DOWN: no ping in "
                               + deathDetectedTimer/1000 +" seconds.", name);
                }
            }
        }
    }

###    POOL_DISABLED

**`org.dcache.pool.classic.PoolV4.java`**, 460, 471, 531, 536, 904

    @Override
    public void afterStart()
    {
        disablePool(PoolV2Mode.DISABLED_STRICT, 1, "Awaiting initialization");
        _pingThread.start();
        new Thread() {
            @Override
            public void run() {
                int mode;
                try {
                    _repository.init();
                    disablePool(PoolV2Mode.DISABLED_RDONLY, 1, "Loading...");
                    _repository.load();
                    enablePool(PoolV2Mode.ENABLED);
                    _flushingThread.start();
                } catch (RuntimeException e) {
                    _log.error(AlarmMarkerFactory.getMarker
                                    (PredefinedAlarm.POOL_DISABLED, _poolName),
                                     "Pool {} initialization failed, repository "
                                     + "reported a problem."
                                     + "Please report this to support@dcache.org.",
                                     _poolName, e);
                    _log.warn("Pool not enabled {}", _poolName);
                    disablePool(PoolV2Mode.DISABLED_DEAD
                                    | PoolV2Mode.DISABLED_STRICT,
                                    666, "Init failed: " + e.getMessage());
                } catch (Throwable e) {
                    _log.error(AlarmMarkerFactory.getMarker
                                    (PredefinedAlarm.POOL_DISABLED, _poolName),
                                     "Pool {} initialization failed, repository "
                                     + "reported a problem ({}).",
                                     _poolName, e.getMessage());
                    _log.warn("Pool not enabled {}", _poolName);
                    disablePool(PoolV2Mode.DISABLED_DEAD
                                    | PoolV2Mode.DISABLED_STRICT,
                                    666, "Init failed: " + e.getMessage());
                }

                _log.info("Repository finished");
            }
        }.start();
    }

    /**
     * Called by subsystems upon serious faults.
     */
    @Override
    public void faultOccurred(FaultEvent event)
    {
        Throwable cause = event.getCause();
        String poolState;
        switch (event.getAction()) {
        case READONLY:
            poolState = "Pool read-only: ";
            disablePool(PoolV2Mode.DISABLED_RDONLY,
                            99, poolState + event.getMessage());
            break;

        case DISABLED:
            poolState = "Pool disabled: ";
            disablePool(PoolV2Mode.DISABLED_STRICT, 99, poolState + event.getMessage());
            break;

        default:
            poolState = "Pool restart required: ";
            disablePool(PoolV2Mode.DISABLED_STRICT
                            | PoolV2Mode.DISABLED_DEAD,
                            666, poolState + event.getMessage());
            break;
        }

        String message = "Fault occurred in " + event.getSource() + ": "
                        + event.getMessage() +". " + poolState;

        if (cause != null) {
            _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.POOL_DISABLED,
                            _poolName),
                            message,
                            cause);
        } else {
            _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.POOL_DISABLED,
                            _poolName),
                            message);
        }
    }

    private class ReplyToPoolFetch
        extends DelayedReply
        implements CompletionHandler<Void, PnfsId>
    {

        ...

        @Override
        public void failed(Throwable exc, PnfsId pnfsId)
        {
            if (exc instanceof CacheException) {
                CacheException ce = (CacheException) exc;
                int errorCode = ce.getRc();
                switch (errorCode) {
                case CacheException.FILE_IN_CACHE:
                    _log.info("Pool already contains replica");
                    _message.setSucceeded();
                    break;
                case CacheException.ERROR_IO_DISK:
                case 41:
                case 42:
                case 43:
                    disablePool(PoolV2Mode.DISABLED_STRICT, errorCode, ce.getMessage());
                    _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.POOL_DISABLED,
                                                            _poolName),
                                    "Error encountered during fetch of {}",
                                    pnfsId,
                                    ce.getMessage());
                    _message.setFailed(errorCode, ce.getMessage());
                    break;
                default:
                    _message.setFailed(errorCode, ce.getMessage());
                    break;
                }
            } else {
                _message.setFailed(1000, exc);
            }
            reply(_message);
        }
    }

###    POOL_SIZE

**`org.dcache.pool.repository.v5.CheckHealthTask.java`**, 216

    private void adjustFreeSpace()
    {
        /* At any time the file system must have at least as much free
         * space as shows in the account. Thus invariantly
         *
         *      _replicaStore.getFreeSpace >= _account.getFree
         *
         * Taking the monitor lock on the account object prevents
         * anybody else from allocating space from the account. Hence
         * throughout the period we have the lock, the file system
         * must have at least as much free space as the account.
         */
        Account account = _account;
        synchronized (account) {
            /* It is not uncommon that file system free space asynchronously from
             * file deletion. Thus after we delete a file, it may take a while
             * before the free space is reported as such by the operating system.
             * To compensate, we suppress this check for a grace period after the
             * last delete.
             */
            if (account.getTimeOfLastFree() > System.currentTimeMillis() - GRACE_PERIOD_ON_FREE) {
                long free = _replicaStore.getFreeSpace();
                long total = _replicaStore.getTotalSpace();

                if (total == 0) {
                    LOGGER.debug("Java reported file system size as 0. Skipping file system size check.");
                    return;
                }

                if (total < account.getTotal()) {
                    LOGGER.warn(AlarmMarkerFactory.getMarker(
                                        PredefinedAlarm.POOL_SIZE, _repository.getPoolName()),
                                "The file system containing the data files "
                                        + "appears to be smaller {} than the configured "
                                        + "pool size {}.",
                                String.format("(%,d bytes)", total),
                                String.format("(%,d bytes)", _account.getTotal()));
                }

                ...
            }
        }
    }

> Another sent at WARN level, should be ERROR.

###    POOL_FREE_SPACE

**`org.dcache.pool.repository.v5.CheckHealthTask.java`**, 228

    private void adjustFreeSpace()
    {
        /* At any time the file system must have at least as much free
         * space as shows in the account. Thus invariantly
         *
         *      _replicaStore.getFreeSpace >= _account.getFree
         *
         * Taking the monitor lock on the account object prevents
         * anybody else from allocating space from the account. Hence
         * throughout the period we have the lock, the file system
         * must have at least as much free space as the account.
         */
        Account account = _account;
        synchronized (account) {
            /* It is not uncommon that file system free space asynchronously from
             * file deletion. Thus after we delete a file, it may take a while
             * before the free space is reported as such by the operating system.
             * To compensate, we suppress this check for a grace period after the
             * last delete.
             */
            if (account.getTimeOfLastFree() > System.currentTimeMillis() - GRACE_PERIOD_ON_FREE) {
                long free = _replicaStore.getFreeSpace();
                long total = _replicaStore.getTotalSpace();

                if (total == 0) {
                    LOGGER.debug("Java reported file system size as 0. Skipping file system size check.");
                    return;
                }

                ...

                if (free < account.getFree()) {
                    long newSize =
                            account.getTotal() - (account.getFree() - free);
                    LOGGER.warn(AlarmMarkerFactory.getMarker(
                                        PredefinedAlarm.POOL_FREE_SPACE, _repository.getPoolName()),
                                "The file system containing the data files "
                                        + "appears to have less free space {} than "
                                        + "expected {}; reducing the pool size to {} "
                                        + "to compensate. Notice that this does not leave "
                                        + "any space for the meta data. If such data is "
                                        + "stored on the same file system, then it is "
                                        + "paramount that the pool size is reconfigured "
                                        + "to leave enough space for the meta data.",
                                String.format("(%,d bytes)", free),
                                String.format("(%,d bytes)", _account.getFree()),
                                String.format("%,d bytes", newSize));
                    account.setTotal(newSize);
                }
            }
        }
    }

> WARN instead of ERROR.

###    BROKEN_FILE

**`org.dcache.pool.repository.v5.WriteHandleImpl.java`**, 402

    /**
     * Fails the operation. Called by close without a successful
     * commit. The file is either removed or marked bad, depending on
     * its state.
     */
    private synchronized void fail()
    {
        long length = _entry.getReplicaSize();
        try {
            adjustReservation(length);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        /* Files from tape or from another pool are deleted in case of
         * errors.
         */
        if (_initialState == ReplicaState.FROM_POOL ||
            _initialState == ReplicaState.FROM_STORE) {
            _targetState = ReplicaState.REMOVED;
        }

        /* Unless replica is to be removed, register cache location and
         * other attributes.
         */
        if (_targetState != ReplicaState.REMOVED) {
            try {
                /* We register cache location separately in the failure flow, because
                 * updating other attributes (such as checksums) may itself trigger
                 * failures in PNFS, and at the very least our cache location should
                 * be registered.
                 */
                _pnfs.addCacheLocation(_entry.getPnfsId(), _repository.getPoolName());
                registerFileAttributesInNameSpace();
            } catch (CacheException e) {
                if (e.getRc() == CacheException.FILE_NOT_FOUND) {
                    _targetState = ReplicaState.REMOVED;
                } else {
                    _log.warn("Failed to register {} after failed replica creation: {}",
                            _fileAttributes, e.getMessage());
                }
            }
        }

        if (_targetState == ReplicaState.REMOVED) {
            try {
                _entry.update(r -> r.setState(ReplicaState.REMOVED));
            } catch (CacheException e) {
                _log.warn("Failed to remove replica: {}", e.getMessage());
            }
        } else {
            PnfsId id = _entry.getPnfsId();
            _log.warn(AlarmMarkerFactory.getMarker(PredefinedAlarm.BROKEN_FILE,
                                                   id.toString(),
                                                   _repository.getPoolName()),
                      "Marking pool entry {} on {} as BROKEN",
                      _entry.getPnfsId(),
                      _repository.getPoolName());
            try {
                _entry.update(r -> r.setState(ReplicaState.BROKEN));
            } catch (CacheException e) {
                _log.warn("Failed to mark replica as broken: {}", e.getMessage());
            }
        }
    }

> This one is also sent as WARN.  Should be ERROR?

**`org.dcache.pool.repository.ConsistentReplicaStore.java`**, 169, 177, 218, 257, 175

    /**
     * Retrieves a CacheRepositoryEntry from the wrapped meta data
     * store. If the entry is missing or fails consistency checks, the
     * entry is reconstructed with information from PNFS.
     */
    @Override
    public ReplicaRecord get(PnfsId id)
        throws IllegalArgumentException, CacheException, InterruptedException
    {
        ReplicaRecord entry = _replicaStore.get(id);
        if (entry != null && isBroken(entry)) {
            _log.warn(String.format(RECOVERING_MSG, id));

            try {
                /* It is safe to remove FROM_STORE files: We have a
                 * copy on HSM anyway. Files in REMOVED or DESTROYED
                 * were about to be deleted, so we can finish the
                 * job.
                 */
                switch (entry.getState()) {
                case FROM_STORE:
                case REMOVED:
                case DESTROYED:
                    _replicaStore.remove(id);
                    _pnfsHandler.clearCacheLocation(id);
                    _log.info(String.format(PARTIAL_FROM_TAPE_MSG, id));
                    return null;
                }

                entry = rebuildEntry(entry);
            } catch (IOException e) {
                throw new DiskErrorCacheException("I/O error in healer: " + e.getMessage());
            } catch (CacheException e) {
                switch (e.getRc()) {
                case CacheException.FILE_NOT_FOUND:
                    _replicaStore.remove(id);
                    _log.warn(String.format(FILE_NOT_FOUND_MSG, id));
                    return null;

                case CacheException.TIMEOUT:
                    throw e;

                default:
                    entry.update(r -> r.setState(ReplicaState.BROKEN));
                    _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.BROKEN_FILE,
                                    id.toString(),
                                    _poolName),
                                    String.format(BAD_MSG, id, e.getMessage()));
                    break;
                }
            } catch (NoSuchAlgorithmException e) {
                entry.update(r -> r.setState(ReplicaState.BROKEN));
                _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.BROKEN_FILE,
                                id.toString(),
                                _poolName),
                                String.format(BAD_MSG, id, e.getMessage()));
            }
        }

        return entry;
    }

    private ReplicaRecord rebuildEntry(ReplicaRecord entry)
            throws CacheException, InterruptedException, IOException, NoSuchAlgorithmException
    {
           PnfsId id = entry.getPnfsId();

           ReplicaState state = entry.getState();

           _log.warn(String.format(FETCHED_STORAGE_INFO_FOR_1$S_FROM_PNFS, id));
           FileAttributes attributesInNameSpace = _pnfsHandler.getFileAttributes(id, REQUIRED_ATTRIBUTES);

            /* If the intended file size is known, then compare it
             * to the actual file size on disk. Fail in case of a
             * mismatch. Notice we do this before the checksum check,
             * as it is a lot cheaper than the checksum check and we
             * may thus safe some time for incomplete files.
             */
            long length = entry.getReplicaSize();
            if (attributesInNameSpace.isDefined(FileAttribute.SIZE) && attributesInNameSpace.getSize() != length) {
                String message = String.format(BAD_SIZE_MSG,
                                               id,
                                               attributesInNameSpace.getSize(),
                                               length);
                _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.BROKEN_FILE,
                                                        id.toString(),
                                                        _poolName),
                                                        message);
                throw new CacheException(message);
            }

            ...

            /* If file size was not registered in the name space, we now replay the registration just as it would happen
             * in WriteHandleImpl. This includes initializing access latency, retention policy, and checksums.
             */
            if (state == ReplicaState.FROM_CLIENT || state == ReplicaState.BROKEN || state == ReplicaState.NEW) {
                if (attributesInNameSpace.isUndefined(ACCESS_LATENCY)) {
                    /* Access latency must have been injected by space manager, so we hope we still
                     * got it stored on the pool.
                     */
                    FileAttributes attributesOnPool = entry.getFileAttributes();
                    if (attributesOnPool.isUndefined(ACCESS_LATENCY)) {
                        String message = String.format(MISSING_ACCESS_LATENCY, id);
                        _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.BROKEN_FILE, id.toString(),
                                        _poolName), message);
                        throw new CacheException(message);
                    }

                    AccessLatency accessLatency = attributesOnPool.getAccessLatency();
                    attributesToUpdate.setAccessLatency(accessLatency);
                    attributesInNameSpace.setAccessLatency(accessLatency);
                    _log.warn(String.format(UPDATE_ACCESS_LATENCY_MSG, id, accessLatency));
                }

                if (attributesInNameSpace.isUndefined(RETENTION_POLICY)) {
                    /* Retention policy must have been injected by space manager, so we hope we still
                     * got it stored on the pool.
                     */
                    FileAttributes attributesOnPool = entry.getFileAttributes();
                    if (attributesOnPool.isUndefined(RETENTION_POLICY)) {
                        String message = String.format(MISSING_RETENTION_POLICY, id);
                        _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.BROKEN_FILE, id.toString(),
                                        _poolName), message);
                        throw new CacheException(message);
                    }

                    RetentionPolicy retentionPolicy = attributesOnPool.getRetentionPolicy();
                    attributesToUpdate.setRetentionPolicy(retentionPolicy);
                    attributesInNameSpace.setRetentionPolicy(retentionPolicy);

                    _log.warn(String.format(UPDATE_RETENTION_POLICY_MSG, id, retentionPolicy));
                }

                ...
            }


            ...

            return entry;
    }


###    CHECKSUM

**`org.dcache.pool.classic.ChecksumScanner.java`**, 454

        private void scanFiles(PnfsId[] repository)
                throws InterruptedException, NoSuchAlgorithmException, IOException
        {
            for (PnfsId id : repository) {
                try {
                    if (_repository.getState(id) == ReplicaState.CACHED ||
                        _repository.getState(id) == ReplicaState.PRECIOUS) {
                        ReplicaDescriptor handle =
                            _repository.openEntry(id, EnumSet.of(OpenFlags.NOATIME));
                        try {
                            _csm.verifyChecksumWithThroughputLimit(handle);
                        } finally {
                            handle.close();
                        }
                    }
                } catch (FileCorruptedCacheException e) {
                    _badCount++;
                    _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.CHECKSUM,
                                                            id.toString(),
                                                            poolName),
                                    "Marking {} on {} as BROKEN: {}",
                                    id,
                                    poolName,
                                    e.getMessage());
                    try {
                        _repository.setState(id, ReplicaState.BROKEN);
                    } catch (CacheException f) {
                        _log.warn("Failed to mark {} as BROKEN: {}", id, f.getMessage());
                    }
                } catch (IOException e) {
                    _unableCount++;
                    throw new IOException("Unable to read " + id + ": " + e.getMessage(), e);
                } catch (FileNotInCacheException | NotInTrashCacheException e) {
                    /* It was removed before we could get it. No problem.
                     */
                } catch (CacheException e) {
                    _log.warn("Scrubber unable to verify {}: {}", id, e.getMessage());
                    _unableCount++;
                }
                _lastFileChecked = id;
                _totalCount++;
                checkpointIfNeeded();
            }
            _lastFileChecked = null;
        }

###    INACCESSIBLE_FILE

**`org.dcache.resilience.handlers.FileOperationHandler.java`**, 447

    /**
     * <p>Called when a pnfsid has been selected from the operation map for
     *      possible processing. Refreshes locations from namespace, and checks
     *      which of those are currently readable.  Sends an alarm if
     *      no operation can occur but should.</p>
     *
     * @return COPY, REMOVE, or VOID if no operation is necessary.
     */
    public Type handleVerification(FileAttributes attributes) {
        PnfsId pnfsId = attributes.getPnfsId();
        FileOperation operation = fileOpMap.getOperation(pnfsId);

        int gindex = operation.getPoolGroup();

        /*
         *  Note that the location-dependent checks are run on this thread
         *  instead of being pre-checked by the FileOperationMap consumer thread
         *  because they require a call to the database.
         */
        try {
            namespace.refreshLocations(attributes);
        } catch (CacheException e) {
            CacheException exception = CacheExceptionUtils.getCacheException(
                            CacheException.DEFAULT_ERROR_CODE,
                            FileTaskCompletionHandler.VERIFY_FAILURE_MESSAGE,
                            pnfsId, null, e.getCause());
            completionHandler.taskFailed(pnfsId, exception);
            return Type.VOID;
        }

        Collection<String> locations
                        = poolInfoMap.getMemberLocations(gindex,
                                                         attributes.getLocations());
        /*
         * Once again, if all the locations are pools now missing
         * from the group, this is a NOP.
         */
        if (locations.isEmpty()) {
            return Type.VOID;
        }

        LOGGER.trace("handleVerification {}, locations {}", pnfsId, locations);

         /*
         *  If we have arrived here, we are expecting there to be an
         *  available source file.  So we need the strictly readable
         *  locations, not just "countable" ones.
         */
        Set<String> readableLocations
                        = poolInfoMap.getReadableLocations(locations);

        LOGGER.trace("handleVerification, {}, readable locations {}", pnfsId,
                        readableLocations);

        if (readableLocations.size() == 0
                        && operation.getRetentionPolicy()
                        != FileOperation.CUSTODIAL) {
            Integer pindex = operation.getParent();
            if (pindex == null) {
                pindex = operation.getSource();
            }

            if (pindex != null) {
                String pool = poolInfoMap.getPool(pindex);
                /*
                 * Send alarm keyed to pool;
                 * this will increment the count on the alarm
                 */
                LOGGER.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.INACCESSIBLE_FILE,
                                pool), INACCESSIBLE_FILE_MESSAGE, pool, pool);
            }

            String error = String.format(
                            "%s currently has no active locations.",
                            pnfsId);
            CacheException exception
                            = CacheExceptionUtils.getCacheException(
                            CacheException.PANIC,
                            FileTaskCompletionHandler.VERIFY_FAILURE_MESSAGE,
                            pnfsId, error, null);
            completionHandler.taskFailed(pnfsId, exception);
            return Type.VOID;
        }

        if (shouldEvictALocation(operation, readableLocations)) {
            return Type.REMOVE;
        }

        LOGGER.trace("handleVerification after eviction check, {}, locations {}",
                        pnfsId, locations);

        return determineTypeFromConstraints(operation,
                                            locations,
                                            readableLocations);
    }

###    FAILED_REPLICATION

**`org.dcache.resilience.handlers.FileTaskCompletionHandler.java`**, 123

    public void taskAborted(PnfsId pnfsId,
                            Set<String> triedSources,
                            int retried,
                            int maxRetries,
                            Exception e) {
        if (retried >= maxRetries) {
            e = new Exception(String.format("Maximum number of attempts "
                                            + "(%s) has been reached",
                                maxRetries), e);
        }

        LOGGER.trace(AlarmMarkerFactory.getMarker(
                                        PredefinedAlarm.FAILED_REPLICATION,
                                        pnfsId.toString()),
                        ABORT_REPLICATION_LOG_MESSAGE, pnfsId,
                        triedSources, new ExceptionMessage(e));
    }

> TRACE!! this obviously was incorrectly set back. Change to ERROR.

**`org.dcache.resilience.data.PoolOperationMap.java`**, 862

    private void reset(String pool, PoolOperation operation) {
        operation.lastUpdate = System.currentTimeMillis();
        operation.group = null;
        operation.unit = null;
        operation.psuAction = PoolOperation.SelectionAction.NONE;
        operation.forceScan = false;
        operation.resetChildren();
        if (poolInfoMap.isResilientPool(pool)) {
            idle.put(pool, operation);
        } else if (operation.state == State.FAILED) {
            LOGGER.error(AlarmMarkerFactory.getMarker(
                            PredefinedAlarm.FAILED_REPLICATION, pool),
                            "{} was removed from resilient group but final scan "
                                            + "failed: {}.", pool,
                            new ExceptionMessage(operation.exception));
        }
    }

###    RESILIENCE_SYNC_FAILURE

**`org.dcache.resilience.handlers.PoolInfoChangeHandler.java`**, 312

    /** Called under synchronization **/
    private void checkLastRefresh() {
        if (System.currentTimeMillis() - lastRefresh
                        > refreshTimeoutUnit.toMillis(refreshTimeout)) {
            String initError = String.format(SYNC_ALARM, new Date(lastRefresh),
                            refreshTimeout, refreshTimeoutUnit);
            LOGGER.error(AlarmMarkerFactory.getMarker(
                            PredefinedAlarm.RESILIENCE_SYNC_FAILURE,
                            "resilience", String.valueOf(lastRefresh)),
                         initError);
        }
    }
