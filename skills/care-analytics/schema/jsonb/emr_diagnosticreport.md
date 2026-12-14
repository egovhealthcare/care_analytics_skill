# emr_diagnosticreport JSONB shapes

Distilled from Pydantic API specs — strong hints, not guarantees; custom serializers can change the stored shape.

## history

- shape unknown — no spec declares this field (check serializers; default is dict)

## meta

- dict, optional — OTPDiagnosticReportReadSpec, OTPDiagnosticReportRetrieveSpec, DiagnosticReportCreateSpec, DiagnosticReportListSpec +3

## category

- dict?, required — OTPDiagnosticReportReadSpec, OTPDiagnosticReportRetrieveSpec
- Coding (valueset-bound), required — DiagnosticReportCreateSpec, DiagnosticReportListSpec, DiagnosticReportRetrieveSpec, DiagnosticReportSpecBase +1

## code

- dict?, required — OTPDiagnosticReportReadSpec, OTPDiagnosticReportRetrieveSpec
- Coding? (valueset-bound), optional — DiagnosticReportCreateSpec, DiagnosticReportListSpec, DiagnosticReportRetrieveSpec, DiagnosticReportSpecBase +1

## definitions

- `Coding`: {system: str?, version: str?, code: str, display: str?}
