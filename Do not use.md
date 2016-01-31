Not Ready
==============

These endpoints exist, but they have problems and probably should not be used yet.

## Endpoints

### geteventlogs

**Usage:** Gets the event logs of a machine. Really, really slow and returns every event log from all time (very very many events).
**Required Fields:** apiKey

```json
{
   "Application":[

   ],
   "Hardware Events":[

   ],
   "Internet Explorer":[

   ],
   "Key Management Service":[

   ],
   "PreEmptive":[

   ],
   "Security":[
      {
         "MachineName":"My-pc",
         "Data":[

         ],
         "Index":1525,
         "Category":"(104)",
         "CategoryNumber":104,
         "EventID":1102,
         "EntryType":8,
         "Message":"The audit log was cleared.\r\nSubject:\r\n\tSecurity ID:\tS-1-5-21-2223160591-1483291277-691628631-1001\r\n\tAccount Name:\tAndrew\r\n\tDomain Name:\tMY-PC\r\n\tLogon ID:\t0x431290",
         "Source":"Microsoft-Windows-Eventlog",
         "ReplacementStrings":[
            "S-1-5-21-2223160591-1483291277-691628631-1001",
        ....
      }
   ]
}
```