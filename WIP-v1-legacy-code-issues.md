## Problems in legacy code

### Verbatim click path implementation
- [functional correctness] no transactional integrity
- Error prone when mail subject is used as filename
- Verhalten bei existierenden Dateinamen in FTP folder verbesserungsfähig 

### Wartbarkeit
- [Modifiability] Keine Config
- [Modifiability] Kein object repository
- [testability] only 1 implicit end-to-end testcase
  - No unit tests
- [Analysability] Code style
  - Argumente inconsistent benannt
  - Data mostly "in" , at best error "out"
  - Flowcharts nach dem Motto "schwach anfangen, stark nachlassen"
  - No modular GUI interactions which makes test cases hard to write
  - arguments as workflow-scope

### Error handling
- [Reliability/Faultlessness] Inconsistent error handling 
- [Reliability/Faultlessness] Keine Business rule exception
- bad input data -> instable handover2human


