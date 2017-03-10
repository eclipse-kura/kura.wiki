# Introduction
The Driver API is very simple and only provide a method to read a list of records:

```
public List<DriverRecord> read(List<DriverRecord> records) throws ConnectionException;
```

Typically the records to read do not change until the Asset configuration is changed by the user.

A ``Driver`` can perform some optimizations to efficiently read the requested records at once.
For example a Modbus driver can read a range of holding registers using a single request.

A Driver may also need to setup an protocol adapter with information derived from the ``Asset`` configuration before data can be read.

Since these operations are costly it's advisable to add methods to ask the driver to prepare reading a given list of records and execute the prepared read:

```
public PreparedRead prepareRead(List<DriverRecord> records) throws ConnectionException;
```

``PreparedRead`` is an interface with the following methods:

```
public List<DriverRecord> execute();
public List<DriverRecord> getDriverRecords();
public void release();
```
