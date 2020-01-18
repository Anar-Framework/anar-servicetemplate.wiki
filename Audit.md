##### Autowire AuditManager Service 


```
 @Autowired
 private AuditManagerService auditManagerService;

```

##### Call audit method

```
    void audit(AuditEvent auditEventEnum, Components appModuleEnum, String refId,
               String refIdType);
```

- AuditEvent {@code Enum} contains the event details namely eventId, eventType and eventName
- Components  {@code Enum} contains the application module details namely moduleId and moduleName
- refId:  the reference id of the audit event
- refIdType: Type of Audit Event