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