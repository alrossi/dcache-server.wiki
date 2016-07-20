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

                if (total < account.getTotal()) {
                    LOGGER.warn(AlarmMarkerFactory.getMarker(
                                        PredefinedAlarm.POOL_SIZE, _repository.getPoolName()),
                                "The file system containing the data files "
                                        + "appears to be smaller {} than the configured "
                                        + "pool size {}.",
                                String.format("(%,d bytes)", total),
                                String.format("(%,d bytes)", _account.getTotal()));
                }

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

###    BROKEN_FILE
###    CHECKSUM
###    INACCESSIBLE_FILE
###    FAILED_REPLICATION
###    RESILIENCE_SYNC_FAILURE