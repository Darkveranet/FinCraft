# Contract Diff Report

_Generated 2026-12-15T00:01:42.456Z_

**Result:** 🚨 Breaking changes detected — requires review

- Total changes: **2460**
- Breaking: **227**
- Additive: **2233**

## 🚨 Breaking

| Operation | Change | Field | Detail |
| --- | --- | --- | --- |
| `retrieveAllCashierJournals` | removed-operation |  |  |
| `retrieveAllCashiers` | removed-operation |  |  |
| `retrieveAllJournalsForTeller` | removed-operation |  |  |
| `retrieveAllMixTaxonomies` | removed-operation |  |  |
| `retrieveAllTransactionsForTeller` | removed-operation |  |  |
| `retrieveMixReport` | removed-operation |  |  |
| `retrieveMixTaxonomyMapping` | removed-operation |  |  |
| `retrieveOneTransactionForTeller` | removed-operation |  |  |
| `retrieveRepaymentScheduleUpdationTyeOptions` | removed-operation |  |  |
| `updateMixTaxonomyMapping` | removed-operation |  |  |
| `approveMakerCheckerEntry` | removed-response-field | auditId |  |
| `createCalendar` | request-type-change | frequency | string → integer |
| `createCalendar` | request-type-change | interval | string → integer |
| `createCalendar` | request-type-change | repeating | string → boolean |
| `createCalendar` | request-type-change | repeatsOnDay | string → integer |
| `createCalendar` | request-type-change | typeId | string → integer |
| `createCalendar` | removed-response-field | changes |  |
| `createCalendar` | removed-response-field | commandId |  |
| `createCalendar` | removed-response-field | creditBureauReportData |  |
| `createCalendar` | removed-response-field | externalIdOrNull |  |
| `createCalendar` | removed-response-field | glimId |  |
| `createCalendar` | removed-response-field | gsimId |  |
| `createCalendar` | removed-response-field | loanExternalId |  |
| `createCalendar` | removed-response-field | officeId |  |
| `createCalendar` | removed-response-field | productId |  |
| `createCalendar` | removed-response-field | resourceExternalId |  |
| `createCalendar` | removed-response-field | resourceIdentifier |  |
| `createCalendar` | removed-response-field | rollbackTransaction |  |
| `createCalendar` | removed-response-field | savingsId |  |
| `createCalendar` | removed-response-field | subResourceExternalId |  |
| `createCalendar` | removed-response-field | subResourceId |  |
| `createCalendar` | removed-response-field | transactionId |  |
| `createCharge` | request-type-change | feeFrequency | string → integer |
| `createCharge` | request-type-change | feeInterval | string → integer |
| `createClientCharge` | request-type-change | amount | integer → number |
| `createClientFamilyMember` | removed-response-field | changes |  |
| `createClientFamilyMember` | removed-response-field | commandId |  |
| `createClientFamilyMember` | removed-response-field | creditBureauReportData |  |
| `createClientFamilyMember` | removed-response-field | externalIdOrNull |  |
| `createClientFamilyMember` | removed-response-field | glimId |  |
| `createClientFamilyMember` | removed-response-field | groupId |  |
| `createClientFamilyMember` | removed-response-field | gsimId |  |
| `createClientFamilyMember` | removed-response-field | loanExternalId |  |
| `createClientFamilyMember` | removed-response-field | loanId |  |
| `createClientFamilyMember` | removed-response-field | officeId |  |
| `createClientFamilyMember` | removed-response-field | productId |  |
| `createClientFamilyMember` | removed-response-field | resourceExternalId |  |
| `createClientFamilyMember` | removed-response-field | resourceIdentifier |  |
| `createClientFamilyMember` | removed-response-field | rollbackTransaction |  |
| `createClientFamilyMember` | removed-response-field | savingsId |  |
| `createClientFamilyMember` | removed-response-field | subResourceExternalId |  |
| `createClientFamilyMember` | removed-response-field | subResourceId |  |
| `createClientFamilyMember` | removed-response-field | transactionId |  |
| `createRecurringDepositProduct` | request-type-change | depositAmount | integer → number |
| `createRecurringDepositProduct` | request-type-change | maxDepositAmount | integer → number |
| `createRecurringDepositProduct` | request-type-change | minDepositAmount | integer → number |
| `createStandingInstruction` | request-type-change | amount | string → number |
| `createStandingInstruction` | request-type-change | fromAccountId | string → integer |
| `createStandingInstruction` | request-type-change | fromAccountType | string → integer |
| `createStandingInstruction` | request-type-change | fromClientId | string → integer |
| `createStandingInstruction` | request-type-change | fromOfficeId | string → integer |
| `createStandingInstruction` | request-type-change | instructionType | string → integer |
| `createStandingInstruction` | request-type-change | priority | string → integer |
| `createStandingInstruction` | request-type-change | recurrenceFrequency | string → integer |
| `createStandingInstruction` | request-type-change | recurrenceInterval | string → integer |
| `createStandingInstruction` | request-type-change | recurrenceType | string → integer |
| `createStandingInstruction` | request-type-change | status | string → integer |
| `createStandingInstruction` | request-type-change | toAccountId | string → integer |
| `createStandingInstruction` | request-type-change | toAccountType | string → integer |
| `createStandingInstruction` | request-type-change | toClientId | string → integer |
| `createStandingInstruction` | request-type-change | toOfficeId | string → integer |
| `createStandingInstruction` | request-type-change | transferType | string → integer |
| `createTeller` | request-type-change | status | string → integer |
| `deleteCalendar` | removed-response-field | changes |  |
| `deleteCalendar` | removed-response-field | clientId |  |
| `deleteCalendar` | removed-response-field | commandId |  |
| `deleteCalendar` | removed-response-field | creditBureauReportData |  |
| `deleteCalendar` | removed-response-field | externalIdOrNull |  |
| `deleteCalendar` | removed-response-field | glimId |  |
| `deleteCalendar` | removed-response-field | groupId |  |
| `deleteCalendar` | removed-response-field | gsimId |  |
| `deleteCalendar` | removed-response-field | loanExternalId |  |
| `deleteCalendar` | removed-response-field | loanId |  |
| `deleteCalendar` | removed-response-field | officeId |  |
| `deleteCalendar` | removed-response-field | productId |  |
| `deleteCalendar` | removed-response-field | resourceExternalId |  |
| `deleteCalendar` | removed-response-field | resourceIdentifier |  |
| `deleteCalendar` | removed-response-field | rollbackTransaction |  |
| `deleteCalendar` | removed-response-field | savingsId |  |
| `deleteCalendar` | removed-response-field | subResourceExternalId |  |
| `deleteCalendar` | removed-response-field | subResourceId |  |
| `deleteCalendar` | removed-response-field | transactionId |  |
| `deleteClientFamilyMember` | removed-response-field | changes |  |
| `deleteClientFamilyMember` | removed-response-field | commandId |  |
| `deleteClientFamilyMember` | removed-response-field | creditBureauReportData |  |
| `deleteClientFamilyMember` | removed-response-field | externalIdOrNull |  |
| `deleteClientFamilyMember` | removed-response-field | glimId |  |
| `deleteClientFamilyMember` | removed-response-field | groupId |  |
| `deleteClientFamilyMember` | removed-response-field | gsimId |  |
| `deleteClientFamilyMember` | removed-response-field | loanExternalId |  |
| `deleteClientFamilyMember` | removed-response-field | loanId |  |
| `deleteClientFamilyMember` | removed-response-field | officeId |  |
| `deleteClientFamilyMember` | removed-response-field | productId |  |
| `deleteClientFamilyMember` | removed-response-field | resourceExternalId |  |
| `deleteClientFamilyMember` | removed-response-field | resourceIdentifier |  |
| `deleteClientFamilyMember` | removed-response-field | rollbackTransaction |  |
| `deleteClientFamilyMember` | removed-response-field | savingsId |  |
| `deleteClientFamilyMember` | removed-response-field | subResourceExternalId |  |
| `deleteClientFamilyMember` | removed-response-field | subResourceId |  |
| `deleteClientFamilyMember` | removed-response-field | transactionId |  |
| `retrieveAuditEntry` | removed-response-field | createdBy |  |
| `retrieveAuditEntry` | removed-response-field | createdDate |  |
| `retrieveAuditEntry` | removed-response-field | lastModifiedBy |  |
| `retrieveAuditEntry` | removed-response-field | lastModifiedDate |  |
| `retrieveClientObligeeDetails` | removed-response-field | obligees |  |
| `retrieveClientObligeeDetailsByExternalId` | removed-response-field | obligees |  |
| `retrieveExternalServicesConfiguration` | removed-response-field | name |  |
| `retrieveExternalServicesConfiguration` | removed-response-field | value |  |
| `retrieveLoansPointInTime` | request-type-change | date | object → string |
| `retrieveLoansPointInTimeByExternalIds` | request-type-change | date | object → string |
| `retrieveOneFixedDepositAccount` | response-type-change | accountNo | integer → string |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | copy |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | emirecalculationEnabled |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | empty |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | interestPauseForEmiCalculationEnabled |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | lastRepaymentPeriod |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | loanTermInDays |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | maturityDate |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | startDate |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | totalCreditedPrincipal |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | totalDueInterest |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | totalDuePrincipal |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | totalOutstandingPrincipal |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | totalPaidInterest |  |
| `retrieveOneInternalProgressiveLoan` | removed-response-field | totalPaidPrincipal |  |
| `retrieveOneProvisioningCriteria` | removed-response-field | provisioningcriteria |  |
| `retrieveOneRecurringDepositAccount` | response-type-change | accountNo | integer → string |
| `retrieveOneRecurringDepositAccount` | removed-response-field | recurringDepositAmount |  |
| `retrieveOneRecurringDepositAccount` | removed-response-field | recurringDepositFrequency |  |
| `retrieveOneRecurringDepositAccount` | removed-response-field | recurringDepositFrequencyType |  |
| `retrieveOneShareAccount` | response-type-change | accountNo | integer → string |
| `retrieveOneShareProduct` | response-type-change | unitPrice | integer → number |
| `retrieveTemplateById` | removed-response-field | entity |  |
| `retrieveTemplateById` | removed-response-field | id |  |
| `retrieveTemplateById` | removed-response-field | mappers |  |
| `retrieveTemplateById` | removed-response-field | name |  |
| `retrieveTemplateById` | removed-response-field | text |  |
| `retrieveTemplateById` | removed-response-field | type |  |
| `retrieveTemplateCharge` | response-type-change | feeOnMonthDay | object → string |
| `retrieveTemplateDetails` | removed-response-field | entity |  |
| `retrieveTemplateDetails` | removed-response-field | id |  |
| `retrieveTemplateDetails` | removed-response-field | mappers |  |
| `retrieveTemplateDetails` | removed-response-field | name |  |
| `retrieveTemplateDetails` | removed-response-field | text |  |
| `retrieveTemplateDetails` | removed-response-field | type |  |
| `retrieveWorkingCapitalLoanActionTemplate` | removed-response-field | classificationOptions |  |
| `retrieveWorkingCapitalLoanActionTemplate` | removed-response-field | expectedAmount |  |
| `retrieveWorkingCapitalLoanActionTemplate` | removed-response-field | expectedMaturityDate |  |
| `retrieveWorkingCapitalLoanActionTemplate` | removed-response-field | loanId |  |
| `retrieveWorkingCapitalLoanActionTemplate` | removed-response-field | paymentTypeOptions |  |
| `retrieveWorkingCapitalLoanByExternalId` | removed-response-field | dailyEir |  |
| `retrieveWorkingCapitalLoanById` | removed-response-field | dailyEir |  |
| `submitApplicationRecurringDepositAccount` | request-type-change | mandatoryRecommendedDepositAmount | integer → number |
| `updateCalendar` | removed-response-field | clientId |  |
| `updateCalendar` | removed-response-field | commandId |  |
| `updateCalendar` | removed-response-field | creditBureauReportData |  |
| `updateCalendar` | removed-response-field | externalIdOrNull |  |
| `updateCalendar` | removed-response-field | glimId |  |
| `updateCalendar` | removed-response-field | groupId |  |
| `updateCalendar` | removed-response-field | gsimId |  |
| `updateCalendar` | removed-response-field | loanExternalId |  |
| `updateCalendar` | removed-response-field | loanId |  |
| `updateCalendar` | removed-response-field | officeId |  |
| `updateCalendar` | removed-response-field | productId |  |
| `updateCalendar` | removed-response-field | resourceExternalId |  |
| `updateCalendar` | removed-response-field | resourceIdentifier |  |
| `updateCalendar` | removed-response-field | rollbackTransaction |  |
| `updateCalendar` | removed-response-field | savingsId |  |
| `updateCalendar` | removed-response-field | subResourceExternalId |  |
| `updateCalendar` | removed-response-field | subResourceId |  |
| `updateCalendar` | removed-response-field | transactionId |  |
| `updateCharge` | request-type-change | feeFrequency | string → integer |
| `updateCharge` | request-type-change | feeInterval | string → integer |
| `updateClientFamilyMember` | removed-response-field | commandId |  |
| `updateClientFamilyMember` | removed-response-field | creditBureauReportData |  |
| `updateClientFamilyMember` | removed-response-field | externalIdOrNull |  |
| `updateClientFamilyMember` | removed-response-field | glimId |  |
| `updateClientFamilyMember` | removed-response-field | groupId |  |
| `updateClientFamilyMember` | removed-response-field | gsimId |  |
| `updateClientFamilyMember` | removed-response-field | loanExternalId |  |
| `updateClientFamilyMember` | removed-response-field | loanId |  |
| `updateClientFamilyMember` | removed-response-field | officeId |  |
| `updateClientFamilyMember` | removed-response-field | productId |  |
| `updateClientFamilyMember` | removed-response-field | resourceExternalId |  |
| `updateClientFamilyMember` | removed-response-field | resourceIdentifier |  |
| `updateClientFamilyMember` | removed-response-field | rollbackTransaction |  |
| `updateClientFamilyMember` | removed-response-field | savingsId |  |
| `updateClientFamilyMember` | removed-response-field | subResourceExternalId |  |
| `updateClientFamilyMember` | removed-response-field | subResourceId |  |
| `updateClientFamilyMember` | removed-response-field | transactionId |  |
| `updateConfiguration` | new-required-request-field | token |  |
| `updateGLAccountMappingFinancialActivityAccount` | removed-response-field | comments |  |
| `updateInternalProgressiveLoan` | removed-response-field | copy |  |
| `updateInternalProgressiveLoan` | removed-response-field | emirecalculationEnabled |  |
| `updateInternalProgressiveLoan` | removed-response-field | empty |  |
| `updateInternalProgressiveLoan` | removed-response-field | interestPauseForEmiCalculationEnabled |  |
| `updateInternalProgressiveLoan` | removed-response-field | lastRepaymentPeriod |  |
| `updateInternalProgressiveLoan` | removed-response-field | loanTermInDays |  |
| `updateInternalProgressiveLoan` | removed-response-field | maturityDate |  |
| `updateInternalProgressiveLoan` | removed-response-field | startDate |  |
| `updateInternalProgressiveLoan` | removed-response-field | totalCreditedPrincipal |  |
| `updateInternalProgressiveLoan` | removed-response-field | totalDueInterest |  |
| `updateInternalProgressiveLoan` | removed-response-field | totalDuePrincipal |  |
| `updateInternalProgressiveLoan` | removed-response-field | totalOutstandingPrincipal |  |
| `updateInternalProgressiveLoan` | removed-response-field | totalPaidInterest |  |
| `updateInternalProgressiveLoan` | removed-response-field | totalPaidPrincipal |  |
| `updateRecurringDepositAccount` | request-type-change | depositAmount | integer → number |
| `updateStandingInstruction` | request-type-change | amount | string → number |
| `updateStandingInstruction` | request-type-change | instructionType | string → integer |
| `updateStandingInstruction` | request-type-change | priority | string → integer |
| `updateStandingInstruction` | request-type-change | recurrenceFrequency | string → integer |
| `updateStandingInstruction` | request-type-change | recurrenceInterval | string → integer |
| `updateStandingInstruction` | request-type-change | recurrenceType | string → integer |
| `updateStandingInstruction` | request-type-change | status | string → integer |
| `updateTeller` | request-type-change | status | string → integer |
| `updateWorkingCapitalLoanRateByExternalId` | new-required-request-field | effectiveDate |  |
| `updateWorkingCapitalLoanRateById` | new-required-request-field | effectiveDate |  |

## ➕ Additive

| Operation | Change | Field | Detail |
| --- | --- | --- | --- |
| `calculatePayoffSchedulePreview` | new-operation |  |  |
| `deleteExternalAssetOwnerLoanProductAttribute` | new-operation |  |  |
| `getWorkingCapitalLoanTransactionTemplateByExternalId` | new-operation |  |  |
| `getWorkingCapitalLoanTransactionTemplateById` | new-operation |  |  |
| `markWorkingCapitalLoanAsFraudByExternalId` | new-operation |  |  |
| `markWorkingCapitalLoanAsFraudById` | new-operation |  |  |
| `retrieveAllAuditsV2` | new-operation |  |  |
| `retrieveAllCentersV2` | new-operation |  |  |
| `retrieveAllFixedDepositAccountsV2` | new-operation |  |  |
| `retrieveAllGroupsV2` | new-operation |  |  |
| `retrieveAllRecurringDepositAccountsV2` | new-operation |  |  |
| `retrieveExternalAssetOwnerLoanAttributes` | new-operation |  |  |
| `retrieveExternalAssetOwnerLoanAttributesByLoanExternalId` | new-operation |  |  |
| `retrieveRepaymentScheduleUpdationTypeOptions` | new-operation |  |  |
| `retrieveTemplateExternalAssetOwnerLoanProductAttributes` | new-operation |  |  |
| `updateExternalAssetOwnerLoanAttribute` | new-operation |  |  |
| `updateLoanStatus` | new-operation |  |  |
| `updateSavingsAccountStatus` | new-operation |  |  |
| `accountTransferOperation` | new-response-field | subResources |  |
| `addAndDeleteDisbursementDetail` | new-response-field | subResources |  |
| `addOrganisationCreditBureau` | new-request-field | alias |  |
| `addOrganisationCreditBureau` | new-request-field | isActive |  |
| `addOrganisationCreditBureau` | new-response-field | changes |  |
| `addOrganisationCreditBureau` | new-response-field | clientId |  |
| `addOrganisationCreditBureau` | new-response-field | commandId |  |
| `addOrganisationCreditBureau` | new-response-field | creditBureauReportData |  |
| `addOrganisationCreditBureau` | new-response-field | externalIdOrNull |  |
| `addOrganisationCreditBureau` | new-response-field | glimId |  |
| `addOrganisationCreditBureau` | new-response-field | groupId |  |
| `addOrganisationCreditBureau` | new-response-field | gsimId |  |
| `addOrganisationCreditBureau` | new-response-field | loanExternalId |  |
| `addOrganisationCreditBureau` | new-response-field | loanId |  |
| `addOrganisationCreditBureau` | new-response-field | officeId |  |
| `addOrganisationCreditBureau` | new-response-field | productId |  |
| `addOrganisationCreditBureau` | new-response-field | resourceExternalId |  |
| `addOrganisationCreditBureau` | new-response-field | resourceId |  |
| `addOrganisationCreditBureau` | new-response-field | resourceIdentifier |  |
| `addOrganisationCreditBureau` | new-response-field | rollbackTransaction |  |
| `addOrganisationCreditBureau` | new-response-field | savingsId |  |
| `addOrganisationCreditBureau` | new-response-field | subResourceExternalId |  |
| `addOrganisationCreditBureau` | new-response-field | subResourceId |  |
| `addOrganisationCreditBureau` | new-response-field | subResources |  |
| `addOrganisationCreditBureau` | new-response-field | transactionId |  |
| `adjustLoanTransaction` | new-response-field | subResources |  |
| `adjustLoanTransactionByLoanAndTransactionExternalId` | new-response-field | subResources |  |
| `adjustLoanTransactionByLoanExternalId` | new-response-field | subResources |  |
| `adjustLoanTransactionByTransactionExternalId` | new-response-field | subResources |  |
| `adjustSavingsAccountTransaction` | new-request-field | dateFormat |  |
| `adjustSavingsAccountTransaction` | new-request-field | locale |  |
| `adjustSavingsAccountTransaction` | new-request-field | paymentTypeId |  |
| `adjustSavingsAccountTransaction` | new-request-field | transactionAmount |  |
| `adjustSavingsAccountTransaction` | new-request-field | transactionDate |  |
| `adjustSavingsAccountTransaction` | new-request-field | transactionTime |  |
| `adjustSavingsAccountTransaction` | new-response-field | changes |  |
| `adjustSavingsAccountTransaction` | new-response-field | clientId |  |
| `adjustSavingsAccountTransaction` | new-response-field | commandId |  |
| `adjustSavingsAccountTransaction` | new-response-field | creditBureauReportData |  |
| `adjustSavingsAccountTransaction` | new-response-field | externalIdOrNull |  |
| `adjustSavingsAccountTransaction` | new-response-field | glimId |  |
| `adjustSavingsAccountTransaction` | new-response-field | groupId |  |
| `adjustSavingsAccountTransaction` | new-response-field | gsimId |  |
| `adjustSavingsAccountTransaction` | new-response-field | loanExternalId |  |
| `adjustSavingsAccountTransaction` | new-response-field | loanId |  |
| `adjustSavingsAccountTransaction` | new-response-field | officeId |  |
| `adjustSavingsAccountTransaction` | new-response-field | productId |  |
| `adjustSavingsAccountTransaction` | new-response-field | resourceExternalId |  |
| `adjustSavingsAccountTransaction` | new-response-field | resourceId |  |
| `adjustSavingsAccountTransaction` | new-response-field | resourceIdentifier |  |
| `adjustSavingsAccountTransaction` | new-response-field | rollbackTransaction |  |
| `adjustSavingsAccountTransaction` | new-response-field | savingsId |  |
| `adjustSavingsAccountTransaction` | new-response-field | subResourceExternalId |  |
| `adjustSavingsAccountTransaction` | new-response-field | subResourceId |  |
| `adjustSavingsAccountTransaction` | new-response-field | subResources |  |
| `adjustSavingsAccountTransaction` | new-response-field | transactionId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-request-field | dateFormat |  |
| `adjustSavingsAccountTransactionByExternalId` | new-request-field | locale |  |
| `adjustSavingsAccountTransactionByExternalId` | new-request-field | paymentTypeId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-request-field | transactionAmount |  |
| `adjustSavingsAccountTransactionByExternalId` | new-request-field | transactionDate |  |
| `adjustSavingsAccountTransactionByExternalId` | new-request-field | transactionTime |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | changes |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | clientId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | commandId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | creditBureauReportData |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | externalIdOrNull |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | glimId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | groupId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | gsimId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | loanExternalId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | loanId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | officeId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | productId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | resourceExternalId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | resourceId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | resourceIdentifier |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | rollbackTransaction |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | savingsId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | subResourceExternalId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | subResourceId |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | subResources |  |
| `adjustSavingsAccountTransactionByExternalId` | new-response-field | transactionId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-request-field | dateFormat |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-request-field | locale |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-request-field | paymentTypeId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-request-field | transactionAmount |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-request-field | transactionDate |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-request-field | transactionTime |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | changes |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | clientId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | commandId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | creditBureauReportData |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | externalIdOrNull |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | glimId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | groupId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | gsimId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | loanExternalId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | loanId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | officeId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | productId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | resourceExternalId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | resourceId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | resourceIdentifier |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | rollbackTransaction |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | savingsId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | subResourceExternalId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | subResourceId |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | subResources |  |
| `adjustSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | transactionId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-request-field | dateFormat |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-request-field | locale |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-request-field | paymentTypeId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-request-field | transactionAmount |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-request-field | transactionDate |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-request-field | transactionTime |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | changes |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | clientId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | commandId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | creditBureauReportData |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | externalIdOrNull |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | glimId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | groupId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | gsimId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | loanExternalId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | loanId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | officeId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | productId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | resourceExternalId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | resourceId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | resourceIdentifier |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | rollbackTransaction |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | savingsId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | subResourceExternalId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | subResourceId |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | subResources |  |
| `adjustSavingsAccountTransactionBySavingsExternalId` | new-response-field | transactionId |  |
| `approveMakerCheckerEntry` | new-response-field | changes |  |
| `approveMakerCheckerEntry` | new-response-field | clientId |  |
| `approveMakerCheckerEntry` | new-response-field | commandId |  |
| `approveMakerCheckerEntry` | new-response-field | creditBureauReportData |  |
| `approveMakerCheckerEntry` | new-response-field | externalIdOrNull |  |
| `approveMakerCheckerEntry` | new-response-field | glimId |  |
| `approveMakerCheckerEntry` | new-response-field | groupId |  |
| `approveMakerCheckerEntry` | new-response-field | gsimId |  |
| `approveMakerCheckerEntry` | new-response-field | loanExternalId |  |
| `approveMakerCheckerEntry` | new-response-field | loanId |  |
| `approveMakerCheckerEntry` | new-response-field | officeId |  |
| `approveMakerCheckerEntry` | new-response-field | productId |  |
| `approveMakerCheckerEntry` | new-response-field | resourceExternalId |  |
| `approveMakerCheckerEntry` | new-response-field | resourceId |  |
| `approveMakerCheckerEntry` | new-response-field | resourceIdentifier |  |
| `approveMakerCheckerEntry` | new-response-field | rollbackTransaction |  |
| `approveMakerCheckerEntry` | new-response-field | savingsId |  |
| `approveMakerCheckerEntry` | new-response-field | subResourceExternalId |  |
| `approveMakerCheckerEntry` | new-response-field | subResourceId |  |
| `approveMakerCheckerEntry` | new-response-field | subResources |  |
| `approveMakerCheckerEntry` | new-response-field | transactionId |  |
| `authenticate` | new-response-field | isTwoFactorAuthenticationRequired |  |
| `calculateOrSubmitLoanApplication` | new-request-field | calendarId |  |
| `calculateOrSubmitLoanApplication` | new-request-field | collateral |  |
| `calculateOrSubmitLoanApplication` | new-request-field | createStandingInstructionAtDisbursement |  |
| `calculateOrSubmitLoanApplication` | new-request-field | firstRepaymentDayOfMonth |  |
| `calculateOrSubmitLoanApplication` | new-request-field | groupId |  |
| `calculateOrSubmitLoanApplication` | new-request-field | interestChargedFromDate |  |
| `calculateOrSubmitLoanApplication` | new-request-field | interestRateDifferential |  |
| `calculateOrSubmitLoanApplication` | new-request-field | isFloatingInterestRate |  |
| `calculateOrSubmitLoanApplication` | new-request-field | isParentAccount |  |
| `calculateOrSubmitLoanApplication` | new-request-field | monthEndDueDateStrategy |  |
| `calculateOrSubmitLoanApplication` | new-request-field | secondRepaymentDayOfMonth |  |
| `calculateOrSubmitLoanApplication` | new-request-field | syncDisbursementWithMeeting |  |
| `calculateOrSubmitLoanApplication` | new-request-field | totalLoan |  |
| `calculateOrSubmitLoanApplication` | new-response-field | glimId |  |
| `createAccountingRule` | new-request-field | allowMultipleCreditEntries |  |
| `createAccountingRule` | new-request-field | allowMultipleDebitEntries |  |
| `createAccountingRule` | new-request-field | creditTags |  |
| `createAccountingRule` | new-request-field | debitTags |  |
| `createAccountTransfer` | new-request-field | accountNumber |  |
| `createAccountTransfer` | new-request-field | bankNumber |  |
| `createAccountTransfer` | new-request-field | checkNumber |  |
| `createAccountTransfer` | new-request-field | paymentTypeId |  |
| `createAccountTransfer` | new-request-field | receiptNumber |  |
| `createAccountTransfer` | new-request-field | routingCode |  |
| `createAccountTransfer` | new-request-field | transferTime |  |
| `createAccountTransfer` | new-response-field | subResourceId |  |
| `createAdHocQuery` | new-response-field | subResources |  |
| `createBreachAction` | new-request-field | restartPeriodFromResetDate |  |
| `createBreachActionByExternalId` | new-request-field | restartPeriodFromResetDate |  |
| `createCalendar` | new-request-field | description |  |
| `createCalendar` | new-request-field | duration |  |
| `createCalendar` | new-request-field | endDate |  |
| `createCalendar` | new-request-field | firstReminder |  |
| `createCalendar` | new-request-field | location |  |
| `createCalendar` | new-request-field | meetingtime |  |
| `createCalendar` | new-request-field | remindById |  |
| `createCalendar` | new-request-field | repeatsOnDayOfMonth |  |
| `createCalendar` | new-request-field | repeatsOnLastWeekdayOfMonth |  |
| `createCalendar` | new-request-field | repeatsOnNthDayOfMonth |  |
| `createCalendar` | new-request-field | secondReminder |  |
| `createCalendar` | new-request-field | timeFormat |  |
| `createCalendar` | new-response-field | entityId |  |
| `createCalendar` | new-response-field | entityType |  |
| `createCashierForTeller` | new-request-field | hourEndTime |  |
| `createCashierForTeller` | new-request-field | hourStartTime |  |
| `createCashierForTeller` | new-request-field | minEndTime |  |
| `createCashierForTeller` | new-request-field | minStartTime |  |
| `createCenter` | new-request-field | activationDate |  |
| `createCenter` | new-request-field | dateFormat |  |
| `createCenter` | new-request-field | externalId |  |
| `createCenter` | new-request-field | groupMembers |  |
| `createCenter` | new-request-field | locale |  |
| `createCenter` | new-request-field | staffId |  |
| `createCenter` | new-request-field | submittedOnDate |  |
| `createCharge` | new-request-field | amortizationCalculationType |  |
| `createCharge` | new-request-field | amortizationDays |  |
| `createCharge` | new-request-field | amortizationIncomeType |  |
| `createCharge` | new-request-field | amortizationPeriodType |  |
| `createCharge` | new-request-field | countFrequencyType |  |
| `createCharge` | new-request-field | enableFreeWithdrawalCharge |  |
| `createCharge` | new-request-field | freeWithdrawalFrequency |  |
| `createCharge` | new-request-field | incomeAccountId |  |
| `createCharge` | new-request-field | restartCountFrequency |  |
| `createClient` | new-request-field | clientNonPersonDetails |  |
| `createClient` | new-request-field | clientTypeId |  |
| `createClient` | new-request-field | savingsProductId |  |
| `createClientAddress` | new-request-field | street |  |
| `createClientAddress` | new-response-field | clientId |  |
| `createClientIdentifier` | new-request-field | dateFormat |  |
| `createClientIdentifier` | new-request-field | expiryDate |  |
| `createClientIdentifier` | new-request-field | issuanceDate |  |
| `createClientIdentifier` | new-request-field | locale |  |
| `createCreditBureauConfiguration` | new-request-field | configkey |  |
| `createCreditBureauConfiguration` | new-request-field | description |  |
| `createCreditBureauConfiguration` | new-request-field | value |  |
| `createCreditBureauConfiguration` | new-response-field | changes |  |
| `createCreditBureauConfiguration` | new-response-field | clientId |  |
| `createCreditBureauConfiguration` | new-response-field | commandId |  |
| `createCreditBureauConfiguration` | new-response-field | creditBureauReportData |  |
| `createCreditBureauConfiguration` | new-response-field | externalIdOrNull |  |
| `createCreditBureauConfiguration` | new-response-field | glimId |  |
| `createCreditBureauConfiguration` | new-response-field | groupId |  |
| `createCreditBureauConfiguration` | new-response-field | gsimId |  |
| `createCreditBureauConfiguration` | new-response-field | loanExternalId |  |
| `createCreditBureauConfiguration` | new-response-field | loanId |  |
| `createCreditBureauConfiguration` | new-response-field | officeId |  |
| `createCreditBureauConfiguration` | new-response-field | productId |  |
| `createCreditBureauConfiguration` | new-response-field | resourceExternalId |  |
| `createCreditBureauConfiguration` | new-response-field | resourceId |  |
| `createCreditBureauConfiguration` | new-response-field | resourceIdentifier |  |
| `createCreditBureauConfiguration` | new-response-field | rollbackTransaction |  |
| `createCreditBureauConfiguration` | new-response-field | savingsId |  |
| `createCreditBureauConfiguration` | new-response-field | subResourceExternalId |  |
| `createCreditBureauConfiguration` | new-response-field | subResourceId |  |
| `createCreditBureauConfiguration` | new-response-field | subResources |  |
| `createCreditBureauConfiguration` | new-response-field | transactionId |  |
| `createCreditBureauLoanProductMapping` | new-request-field | isActive |  |
| `createCreditBureauLoanProductMapping` | new-request-field | isCreditcheckMandatory |  |
| `createCreditBureauLoanProductMapping` | new-request-field | loanProductId |  |
| `createCreditBureauLoanProductMapping` | new-request-field | locale |  |
| `createCreditBureauLoanProductMapping` | new-request-field | skipCreditcheckInFailure |  |
| `createCreditBureauLoanProductMapping` | new-request-field | stalePeriod |  |
| `createCreditBureauLoanProductMapping` | new-response-field | changes |  |
| `createCreditBureauLoanProductMapping` | new-response-field | clientId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | commandId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | creditBureauReportData |  |
| `createCreditBureauLoanProductMapping` | new-response-field | externalIdOrNull |  |
| `createCreditBureauLoanProductMapping` | new-response-field | glimId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | groupId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | gsimId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | loanExternalId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | loanId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | officeId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | productId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | resourceExternalId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | resourceId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | resourceIdentifier |  |
| `createCreditBureauLoanProductMapping` | new-response-field | rollbackTransaction |  |
| `createCreditBureauLoanProductMapping` | new-response-field | savingsId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | subResourceExternalId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | subResourceId |  |
| `createCreditBureauLoanProductMapping` | new-response-field | subResources |  |
| `createCreditBureauLoanProductMapping` | new-response-field | transactionId |  |
| `createDocument` | new-request-field | expiryDate |  |
| `createDocument` | new-request-field | issuanceDate |  |
| `createEmail` | new-request-field | clientId |  |
| `createEmail` | new-request-field | emailMessage |  |
| `createEmail` | new-request-field | emailSubject |  |
| `createEmail` | new-request-field | locale |  |
| `createEmail` | new-request-field | staffId |  |
| `createEmail` | new-response-field | changes |  |
| `createEmail` | new-response-field | clientId |  |
| `createEmail` | new-response-field | commandId |  |
| `createEmail` | new-response-field | creditBureauReportData |  |
| `createEmail` | new-response-field | externalIdOrNull |  |
| `createEmail` | new-response-field | glimId |  |
| `createEmail` | new-response-field | groupId |  |
| `createEmail` | new-response-field | gsimId |  |
| `createEmail` | new-response-field | loanExternalId |  |
| `createEmail` | new-response-field | loanId |  |
| `createEmail` | new-response-field | officeId |  |
| `createEmail` | new-response-field | productId |  |
| `createEmail` | new-response-field | resourceExternalId |  |
| `createEmail` | new-response-field | resourceId |  |
| `createEmail` | new-response-field | resourceIdentifier |  |
| `createEmail` | new-response-field | rollbackTransaction |  |
| `createEmail` | new-response-field | savingsId |  |
| `createEmail` | new-response-field | subResourceExternalId |  |
| `createEmail` | new-response-field | subResourceId |  |
| `createEmail` | new-response-field | subResources |  |
| `createEmail` | new-response-field | transactionId |  |
| `createExternalAssetOwnerLoanProductAttribute` | new-response-field | subResources |  |
| `createFixedDepositAccount` | new-request-field | charges |  |
| `createFixedDepositAccount` | new-request-field | inMultiplesOfDepositTerm |  |
| `createFixedDepositAccount` | new-request-field | inMultiplesOfDepositTermTypeId |  |
| `createFixedDepositAccount` | new-request-field | interestCalculationDaysInYearType |  |
| `createFixedDepositAccount` | new-request-field | interestCalculationType |  |
| `createFixedDepositAccount` | new-request-field | interestCompoundingPeriodType |  |
| `createFixedDepositAccount` | new-request-field | interestPostingPeriodType |  |
| `createFixedDepositAccount` | new-request-field | isRateChartOverridden |  |
| `createFixedDepositAccount` | new-request-field | linkAccountId |  |
| `createFixedDepositAccount` | new-request-field | lockinPeriodFrequency |  |
| `createFixedDepositAccount` | new-request-field | lockinPeriodFrequencyType |  |
| `createFixedDepositAccount` | new-request-field | maturityInstructionId |  |
| `createFixedDepositAccount` | new-request-field | maxDepositTerm |  |
| `createFixedDepositAccount` | new-request-field | maxDepositTermTypeId |  |
| `createFixedDepositAccount` | new-request-field | minDepositTerm |  |
| `createFixedDepositAccount` | new-request-field | minDepositTermTypeId |  |
| `createFixedDepositAccount` | new-request-field | monthDayFormat |  |
| `createFixedDepositAccount` | new-request-field | nominalAnnualInterestRate |  |
| `createFixedDepositAccount` | new-request-field | preClosurePenalApplicable |  |
| `createFixedDepositAccount` | new-request-field | preClosurePenalInterest |  |
| `createFixedDepositAccount` | new-request-field | preClosurePenalInterestOnTypeId |  |
| `createFixedDepositAccount` | new-request-field | transferInterestToSavings |  |
| `createFixedDepositAccount` | new-request-field | transferToSavingsId |  |
| `createFixedDepositProduct` | new-request-field | closeDate |  |
| `createFixedDepositProduct` | new-request-field | dateFormat |  |
| `createFixedDepositProduct` | new-request-field | depositAmount |  |
| `createFixedDepositProduct` | new-request-field | feesReceivableAccountId |  |
| `createFixedDepositProduct` | new-request-field | inMultiplesOfDepositTerm |  |
| `createFixedDepositProduct` | new-request-field | inMultiplesOfDepositTermTypeId |  |
| `createFixedDepositProduct` | new-request-field | incomeFromFeeAccountId |  |
| `createFixedDepositProduct` | new-request-field | incomeFromPenaltyAccountId |  |
| `createFixedDepositProduct` | new-request-field | interestOnSavingsAccountId |  |
| `createFixedDepositProduct` | new-request-field | interestPayableAccountId |  |
| `createFixedDepositProduct` | new-request-field | lockinPeriodFrequency |  |
| `createFixedDepositProduct` | new-request-field | lockinPeriodFrequencyType |  |
| `createFixedDepositProduct` | new-request-field | penaltiesReceivableAccountId |  |
| `createFixedDepositProduct` | new-request-field | savingsControlAccountId |  |
| `createFixedDepositProduct` | new-request-field | savingsReferenceAccountId |  |
| `createFixedDepositProduct` | new-request-field | startDate |  |
| `createFixedDepositProduct` | new-request-field | taxGroupId |  |
| `createFixedDepositProduct` | new-request-field | transfersInSuspenseAccountId |  |
| `createFixedDepositProduct` | new-request-field | withHoldTax |  |
| `createGLJournalEntry` | new-request-field | accountingRule |  |
| `createGroup` | new-request-field | accountNo |  |
| `createGroup` | new-request-field | activationDate |  |
| `createGroup` | new-request-field | centerId |  |
| `createGroup` | new-request-field | clientMembers |  |
| `createGroup` | new-request-field | datatables |  |
| `createGroup` | new-request-field | dateFormat |  |
| `createGroup` | new-request-field | externalId |  |
| `createGroup` | new-request-field | locale |  |
| `createGroup` | new-request-field | staffId |  |
| `createGroup` | new-request-field | submittedOnDate |  |
| `createGuarantor` | new-response-field | subResources |  |
| `createLoanInterestPause` | new-response-field | subResources |  |
| `createLoanInterestPauseByExternalId` | new-response-field | subResources |  |
| `createLoanProduct` | new-request-field | defaultDifferentialLendingRate |  |
| `createLoanProduct` | new-request-field | enableChargeAmortization |  |
| `createLoanProduct` | new-request-field | firstRepaymentDayOfMonth |  |
| `createLoanProduct` | new-request-field | floatingRatesId |  |
| `createLoanProduct` | new-request-field | interestRateDifferential |  |
| `createLoanProduct` | new-request-field | isFloatingInterestRateCalculationAllowed |  |
| `createLoanProduct` | new-request-field | mandatoryGuarantee |  |
| `createLoanProduct` | new-request-field | maxDifferentialLendingRate |  |
| `createLoanProduct` | new-request-field | maximumGap |  |
| `createLoanProduct` | new-request-field | minDifferentialLendingRate |  |
| `createLoanProduct` | new-request-field | minimumGap |  |
| `createLoanProduct` | new-request-field | minimumGuaranteeFromGuarantor |  |
| `createLoanProduct` | new-request-field | minimumGuaranteeFromOwnFunds |  |
| `createLoanProduct` | new-request-field | monthEndDueDateStrategy |  |
| `createLoanProduct` | new-request-field | recalculationCompoundingFrequencyDayOfWeekType |  |
| `createLoanProduct` | new-request-field | recalculationRestFrequencyDayOfWeekType |  |
| `createLoanProduct` | new-request-field | recalculationRestFrequencyOnDayType |  |
| `createLoanProduct` | new-request-field | secondRepaymentDayOfMonth |  |
| `createLoanProduct` | new-request-field | supportedFeeRefundTypes |  |
| `createLoanProduct` | new-request-field | syncExpectedWithDisbursementDate |  |
| `createMap` | new-response-field | changes |  |
| `createMap` | new-response-field | clientId |  |
| `createMap` | new-response-field | commandId |  |
| `createMap` | new-response-field | creditBureauReportData |  |
| `createMap` | new-response-field | externalIdOrNull |  |
| `createMap` | new-response-field | glimId |  |
| `createMap` | new-response-field | groupId |  |
| `createMap` | new-response-field | gsimId |  |
| `createMap` | new-response-field | loanExternalId |  |
| `createMap` | new-response-field | loanId |  |
| `createMap` | new-response-field | officeId |  |
| `createMap` | new-response-field | productId |  |
| `createMap` | new-response-field | resourceExternalId |  |
| `createMap` | new-response-field | resourceId |  |
| `createMap` | new-response-field | resourceIdentifier |  |
| `createMap` | new-response-field | rollbackTransaction |  |
| `createMap` | new-response-field | savingsId |  |
| `createMap` | new-response-field | subResourceExternalId |  |
| `createMap` | new-response-field | subResourceId |  |
| `createMap` | new-response-field | subResources |  |
| `createMap` | new-response-field | transactionId |  |
| `createProvisioningCategory` | new-response-field | subResources |  |
| `createProvisioningCriteria` | new-request-field | definitions |  |
| `createQuote` | new-response-field | subResources |  |
| `createRate` | new-response-field | subResources |  |
| `createRecurringDepositProduct` | new-request-field | closeDate |  |
| `createRecurringDepositProduct` | new-request-field | dateFormat |  |
| `createRecurringDepositProduct` | new-request-field | inMultiplesOfDepositTerm |  |
| `createRecurringDepositProduct` | new-request-field | inMultiplesOfDepositTermTypeId |  |
| `createRecurringDepositProduct` | new-request-field | incomeFromFeeAccountId |  |
| `createRecurringDepositProduct` | new-request-field | incomeFromPenaltyAccountId |  |
| `createRecurringDepositProduct` | new-request-field | interestOnSavingsAccountId |  |
| `createRecurringDepositProduct` | new-request-field | isMandatoryDeposit |  |
| `createRecurringDepositProduct` | new-request-field | lockinPeriodFrequency |  |
| `createRecurringDepositProduct` | new-request-field | lockinPeriodFrequencyType |  |
| `createRecurringDepositProduct` | new-request-field | recurringFrequency |  |
| `createRecurringDepositProduct` | new-request-field | recurringFrequencyType |  |
| `createRecurringDepositProduct` | new-request-field | savingsControlAccountId |  |
| `createRecurringDepositProduct` | new-request-field | savingsReferenceAccountId |  |
| `createRecurringDepositProduct` | new-request-field | startDate |  |
| `createRecurringDepositProduct` | new-request-field | taxGroupId |  |
| `createRecurringDepositProduct` | new-request-field | transfersInSuspenseAccountId |  |
| `createRecurringDepositProduct` | new-request-field | withHoldTax |  |
| `createReport` | new-request-field | useReport |  |
| `createRescheduleLoan` | new-request-field | recalculateInterest |  |
| `createSavingsAccountCharge` | new-request-field | feeOnMonthDay |  |
| `createSavingsAccountCharge` | new-request-field | monthDayFormat |  |
| `createSavingsAccountTransaction` | new-request-field | checkNumber |  |
| `createSavingsAccountTransaction` | new-request-field | note |  |
| `createSavingsAccountTransaction` | new-request-field | postInterestManualOrAutomatic |  |
| `createSavingsAccountTransaction` | new-request-field | receiptNumber |  |
| `createSavingsAccountTransaction` | new-request-field | routingCode |  |
| `createSavingsAccountTransaction` | new-request-field | savingsArray |  |
| `createSavingsAccountTransaction` | new-request-field | transactionTime |  |
| `createSavingsAccountTransactionBySavingsExternalId` | new-request-field | checkNumber |  |
| `createSavingsAccountTransactionBySavingsExternalId` | new-request-field | note |  |
| `createSavingsAccountTransactionBySavingsExternalId` | new-request-field | postInterestManualOrAutomatic |  |
| `createSavingsAccountTransactionBySavingsExternalId` | new-request-field | receiptNumber |  |
| `createSavingsAccountTransactionBySavingsExternalId` | new-request-field | routingCode |  |
| `createSavingsAccountTransactionBySavingsExternalId` | new-request-field | savingsArray |  |
| `createSavingsAccountTransactionBySavingsExternalId` | new-request-field | transactionTime |  |
| `createSavingsProduct` | new-request-field | daysToDormancy |  |
| `createSavingsProduct` | new-request-field | daysToEscheat |  |
| `createSavingsProduct` | new-request-field | daysToInactive |  |
| `createSavingsProduct` | new-request-field | feesReceivableAccountId |  |
| `createSavingsProduct` | new-request-field | incomeFromFeeAccountId |  |
| `createSavingsProduct` | new-request-field | incomeFromInterestId |  |
| `createSavingsProduct` | new-request-field | incomeFromPenaltyAccountId |  |
| `createSavingsProduct` | new-request-field | interestOnSavingsAccountId |  |
| `createSavingsProduct` | new-request-field | interestPayableAccountId |  |
| `createSavingsProduct` | new-request-field | interestReceivableAccountId |  |
| `createSavingsProduct` | new-request-field | lienAllowed |  |
| `createSavingsProduct` | new-request-field | lockinPeriodFrequency |  |
| `createSavingsProduct` | new-request-field | lockinPeriodFrequencyType |  |
| `createSavingsProduct` | new-request-field | maxAllowedLienLimit |  |
| `createSavingsProduct` | new-request-field | minBalanceForInterestCalculation |  |
| `createSavingsProduct` | new-request-field | minRequiredBalance |  |
| `createSavingsProduct` | new-request-field | nominalAnnualInterestRateOverdraft |  |
| `createSavingsProduct` | new-request-field | overdraftLimit |  |
| `createSavingsProduct` | new-request-field | overdraftPortfolioControlId |  |
| `createSavingsProduct` | new-request-field | penaltiesReceivableAccountId |  |
| `createSavingsProduct` | new-request-field | savingsControlAccountId |  |
| `createSavingsProduct` | new-request-field | savingsReferenceAccountId |  |
| `createSavingsProduct` | new-request-field | taxGroupId |  |
| `createSavingsProduct` | new-request-field | transfersInSuspenseAccountId |  |
| `createSavingsProduct` | new-request-field | writeOffAccountId |  |
| `createShareAccount` | new-request-field | accountNumber |  |
| `createShareAccount` | new-request-field | bankNumber |  |
| `createShareAccount` | new-request-field | checkNumber |  |
| `createShareAccount` | new-request-field | paymentTypeId |  |
| `createShareAccount` | new-request-field | receiptNumber |  |
| `createShareAccount` | new-request-field | routingCode |  |
| `createShareDividend` | new-request-field | dateFormat |  |
| `createShareDividend` | new-request-field | dividendAmount |  |
| `createShareDividend` | new-request-field | dividendPeriodEndDate |  |
| `createShareDividend` | new-request-field | dividendPeriodStartDate |  |
| `createShareDividend` | new-request-field | locale |  |
| `createShareDividend` | new-response-field | changes |  |
| `createShareDividend` | new-response-field | clientId |  |
| `createShareDividend` | new-response-field | commandId |  |
| `createShareDividend` | new-response-field | creditBureauReportData |  |
| `createShareDividend` | new-response-field | externalIdOrNull |  |
| `createShareDividend` | new-response-field | glimId |  |
| `createShareDividend` | new-response-field | groupId |  |
| `createShareDividend` | new-response-field | gsimId |  |
| `createShareDividend` | new-response-field | loanExternalId |  |
| `createShareDividend` | new-response-field | loanId |  |
| `createShareDividend` | new-response-field | officeId |  |
| `createShareDividend` | new-response-field | productId |  |
| `createShareDividend` | new-response-field | resourceExternalId |  |
| `createShareDividend` | new-response-field | resourceId |  |
| `createShareDividend` | new-response-field | resourceIdentifier |  |
| `createShareDividend` | new-response-field | rollbackTransaction |  |
| `createShareDividend` | new-response-field | savingsId |  |
| `createShareDividend` | new-response-field | subResourceExternalId |  |
| `createShareDividend` | new-response-field | subResourceId |  |
| `createShareDividend` | new-response-field | subResources |  |
| `createShareDividend` | new-response-field | transactionId |  |
| `createShareProduct` | new-request-field | incomeFromFeeAccountId |  |
| `createShareProduct` | new-request-field | paymentChannelToFundSourceMappings |  |
| `createShareProduct` | new-request-field | shareEquityId |  |
| `createShareProduct` | new-request-field | shareReferenceId |  |
| `createShareProduct` | new-request-field | shareSuspenseId |  |
| `createSms` | new-response-field | subResources |  |
| `createSmsCampaign` | new-request-field | campaignName |  |
| `createSmsCampaign` | new-request-field | campaignType |  |
| `createSmsCampaign` | new-request-field | dateFormat |  |
| `createSmsCampaign` | new-request-field | dateTimeFormat |  |
| `createSmsCampaign` | new-request-field | frequency |  |
| `createSmsCampaign` | new-request-field | interval |  |
| `createSmsCampaign` | new-request-field | isNotification |  |
| `createSmsCampaign` | new-request-field | locale |  |
| `createSmsCampaign` | new-request-field | message |  |
| `createSmsCampaign` | new-request-field | paramValue |  |
| `createSmsCampaign` | new-request-field | providerId |  |
| `createSmsCampaign` | new-request-field | recurrenceStartDate |  |
| `createSmsCampaign` | new-request-field | repeatsOnDay |  |
| `createSmsCampaign` | new-request-field | runReportId |  |
| `createSmsCampaign` | new-request-field | submittedOnDate |  |
| `createSmsCampaign` | new-request-field | triggerType |  |
| `createSmsCampaign` | new-response-field | subResources |  |
| `createStandingInstruction` | new-request-field | allowPartialTransfer |  |
| `createTeller` | new-request-field | endDate |  |
| `createTransactionRequest` | new-response-field | subResources |  |
| `createWorkingCapitalBreach` | new-response-field | subResources |  |
| `createWorkingCapitalLoanNearBreachActionByExternalId` | new-response-field | subResources |  |
| `createWorkingCapitalLoanNearBreachActionById` | new-response-field | subResources |  |
| `createWorkingCapitalLoanProduct` | new-request-field | annualEir |  |
| `createWorkingCapitalLoanProduct` | new-request-field | maxAnnualEir |  |
| `createWorkingCapitalLoanProduct` | new-request-field | maxPaymentAmount |  |
| `createWorkingCapitalLoanProduct` | new-request-field | minAnnualEir |  |
| `createWorkingCapitalLoanProduct` | new-request-field | minPaymentAmount |  |
| `createWorkingCapitalLoanProduct` | new-request-field | paymentAmount |  |
| `createWorkingCapitalLoanProduct` | new-request-field | paymentAmountCalculationStrategy |  |
| `createWorkingCapitalNearBreach` | new-response-field | subResources |  |
| `delete` | new-response-field | changes |  |
| `delete` | new-response-field | clientId |  |
| `delete` | new-response-field | commandId |  |
| `delete` | new-response-field | creditBureauReportData |  |
| `delete` | new-response-field | externalIdOrNull |  |
| `delete` | new-response-field | glimId |  |
| `delete` | new-response-field | groupId |  |
| `delete` | new-response-field | gsimId |  |
| `delete` | new-response-field | loanExternalId |  |
| `delete` | new-response-field | loanId |  |
| `delete` | new-response-field | officeId |  |
| `delete` | new-response-field | productId |  |
| `delete` | new-response-field | resourceExternalId |  |
| `delete` | new-response-field | resourceId |  |
| `delete` | new-response-field | resourceIdentifier |  |
| `delete` | new-response-field | rollbackTransaction |  |
| `delete` | new-response-field | savingsId |  |
| `delete` | new-response-field | subResourceExternalId |  |
| `delete` | new-response-field | subResourceId |  |
| `delete` | new-response-field | subResources |  |
| `delete` | new-response-field | transactionId |  |
| `delete_2` | new-response-field | changes |  |
| `delete_2` | new-response-field | clientId |  |
| `delete_2` | new-response-field | commandId |  |
| `delete_2` | new-response-field | creditBureauReportData |  |
| `delete_2` | new-response-field | externalIdOrNull |  |
| `delete_2` | new-response-field | glimId |  |
| `delete_2` | new-response-field | groupId |  |
| `delete_2` | new-response-field | gsimId |  |
| `delete_2` | new-response-field | loanExternalId |  |
| `delete_2` | new-response-field | loanId |  |
| `delete_2` | new-response-field | officeId |  |
| `delete_2` | new-response-field | productId |  |
| `delete_2` | new-response-field | resourceExternalId |  |
| `delete_2` | new-response-field | resourceId |  |
| `delete_2` | new-response-field | resourceIdentifier |  |
| `delete_2` | new-response-field | rollbackTransaction |  |
| `delete_2` | new-response-field | savingsId |  |
| `delete_2` | new-response-field | subResourceExternalId |  |
| `delete_2` | new-response-field | subResourceId |  |
| `delete_2` | new-response-field | subResources |  |
| `delete_2` | new-response-field | transactionId |  |
| `deleteAccountIdentifier` | new-response-field | subResources |  |
| `deleteAccountIdentifier_1` | new-response-field | subResources |  |
| `deleteAdHocQuery` | new-response-field | subResources |  |
| `deleteCodeValue` | new-response-field | subResourceId |  |
| `deleteCodeValue_1` | new-response-field | subResourceId |  |
| `deleteCreditReport` | new-response-field | changes |  |
| `deleteCreditReport` | new-response-field | clientId |  |
| `deleteCreditReport` | new-response-field | commandId |  |
| `deleteCreditReport` | new-response-field | creditBureauReportData |  |
| `deleteCreditReport` | new-response-field | externalIdOrNull |  |
| `deleteCreditReport` | new-response-field | glimId |  |
| `deleteCreditReport` | new-response-field | groupId |  |
| `deleteCreditReport` | new-response-field | gsimId |  |
| `deleteCreditReport` | new-response-field | loanExternalId |  |
| `deleteCreditReport` | new-response-field | loanId |  |
| `deleteCreditReport` | new-response-field | officeId |  |
| `deleteCreditReport` | new-response-field | productId |  |
| `deleteCreditReport` | new-response-field | resourceExternalId |  |
| `deleteCreditReport` | new-response-field | resourceId |  |
| `deleteCreditReport` | new-response-field | resourceIdentifier |  |
| `deleteCreditReport` | new-response-field | rollbackTransaction |  |
| `deleteCreditReport` | new-response-field | savingsId |  |
| `deleteCreditReport` | new-response-field | subResourceExternalId |  |
| `deleteCreditReport` | new-response-field | subResourceId |  |
| `deleteCreditReport` | new-response-field | subResources |  |
| `deleteCreditReport` | new-response-field | transactionId |  |
| `deleteDatatableEntries` | new-response-field | clientId |  |
| `deleteDatatableEntries` | new-response-field | groupId |  |
| `deleteDatatableEntries` | new-response-field | loanId |  |
| `deleteDatatableEntries` | new-response-field | savingsId |  |
| `deleteDatatableEntries` | new-response-field | transactionId |  |
| `deleteEmail` | new-response-field | changes |  |
| `deleteEmail` | new-response-field | clientId |  |
| `deleteEmail` | new-response-field | commandId |  |
| `deleteEmail` | new-response-field | creditBureauReportData |  |
| `deleteEmail` | new-response-field | externalIdOrNull |  |
| `deleteEmail` | new-response-field | glimId |  |
| `deleteEmail` | new-response-field | groupId |  |
| `deleteEmail` | new-response-field | gsimId |  |
| `deleteEmail` | new-response-field | loanExternalId |  |
| `deleteEmail` | new-response-field | loanId |  |
| `deleteEmail` | new-response-field | officeId |  |
| `deleteEmail` | new-response-field | productId |  |
| `deleteEmail` | new-response-field | resourceExternalId |  |
| `deleteEmail` | new-response-field | resourceId |  |
| `deleteEmail` | new-response-field | resourceIdentifier |  |
| `deleteEmail` | new-response-field | rollbackTransaction |  |
| `deleteEmail` | new-response-field | savingsId |  |
| `deleteEmail` | new-response-field | subResourceExternalId |  |
| `deleteEmail` | new-response-field | subResourceId |  |
| `deleteEmail` | new-response-field | subResources |  |
| `deleteEmail` | new-response-field | transactionId |  |
| `deleteGuarantor` | new-response-field | subResources |  |
| `deleteProvisioningCategory` | new-response-field | subResources |  |
| `deleteSms` | new-response-field | subResources |  |
| `deleteSmsCampaign` | new-response-field | subResources |  |
| `deleteTeller` | new-response-field | subResources |  |
| `deleteWorkingCapitalBreach` | new-response-field | subResources |  |
| `deleteWorkingCapitalNearBreach` | new-response-field | subResources |  |
| `disburseLoan` | new-response-field | changes |  |
| `disburseLoan` | new-response-field | clientId |  |
| `disburseLoan` | new-response-field | commandId |  |
| `disburseLoan` | new-response-field | creditBureauReportData |  |
| `disburseLoan` | new-response-field | externalIdOrNull |  |
| `disburseLoan` | new-response-field | glimId |  |
| `disburseLoan` | new-response-field | groupId |  |
| `disburseLoan` | new-response-field | gsimId |  |
| `disburseLoan` | new-response-field | loanExternalId |  |
| `disburseLoan` | new-response-field | loanId |  |
| `disburseLoan` | new-response-field | officeId |  |
| `disburseLoan` | new-response-field | productId |  |
| `disburseLoan` | new-response-field | resourceExternalId |  |
| `disburseLoan` | new-response-field | resourceId |  |
| `disburseLoan` | new-response-field | resourceIdentifier |  |
| `disburseLoan` | new-response-field | rollbackTransaction |  |
| `disburseLoan` | new-response-field | savingsId |  |
| `disburseLoan` | new-response-field | subResourceExternalId |  |
| `disburseLoan` | new-response-field | subResourceId |  |
| `disburseLoan` | new-response-field | subResources |  |
| `disburseLoan` | new-response-field | transactionId |  |
| `executeInlineJob` | new-request-field | savingsIds |  |
| `executeJob` | new-response-field | resourceId |  |
| `executeJobByShortName` | new-response-field | resourceId |  |
| `executeWorkingCapitalLoanTransactionByExternalId` | new-request-field | chargeOffReasonId |  |
| `executeWorkingCapitalLoanTransactionByExternalId` | new-request-field | relatedExternalResourceId |  |
| `executeWorkingCapitalLoanTransactionByExternalId` | new-request-field | reversalExternalId |  |
| `executeWorkingCapitalLoanTransactionByExternalId` | new-request-field | writeoffReasonId |  |
| `executeWorkingCapitalLoanTransactionById` | new-request-field | chargeOffReasonId |  |
| `executeWorkingCapitalLoanTransactionById` | new-request-field | relatedExternalResourceId |  |
| `executeWorkingCapitalLoanTransactionById` | new-request-field | reversalExternalId |  |
| `executeWorkingCapitalLoanTransactionById` | new-request-field | writeoffReasonId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-request-field | classificationId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-request-field | dateFormat |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-request-field | externalId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-request-field | locale |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-request-field | note |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-request-field | paymentDetails |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-request-field | transactionAmount |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-request-field | transactionDate |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-response-field | changes |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-response-field | subResourceExternalId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId` | new-response-field | subResourceId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-request-field | classificationId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-request-field | dateFormat |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-request-field | externalId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-request-field | locale |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-request-field | note |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-request-field | paymentDetails |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-request-field | transactionAmount |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-request-field | transactionDate |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-response-field | changes |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-response-field | subResourceExternalId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId` | new-response-field | subResourceId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-request-field | classificationId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-request-field | dateFormat |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-request-field | externalId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-request-field | locale |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-request-field | note |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-request-field | paymentDetails |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-request-field | transactionAmount |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-request-field | transactionDate |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-response-field | changes |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-response-field | subResourceExternalId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId` | new-response-field | subResourceId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-request-field | classificationId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-request-field | dateFormat |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-request-field | externalId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-request-field | locale |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-request-field | note |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-request-field | paymentDetails |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-request-field | transactionAmount |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-request-field | transactionDate |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-response-field | changes |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-response-field | subResourceExternalId |  |
| `executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId` | new-response-field | subResourceId |  |
| `fetchCreditReport` | new-request-field | NRC |  |
| `fetchCreditReport` | new-request-field | creditBureauID |  |
| `fetchCreditReport` | new-response-field | changes |  |
| `fetchCreditReport` | new-response-field | clientId |  |
| `fetchCreditReport` | new-response-field | commandId |  |
| `fetchCreditReport` | new-response-field | creditBureauReportData |  |
| `fetchCreditReport` | new-response-field | externalIdOrNull |  |
| `fetchCreditReport` | new-response-field | glimId |  |
| `fetchCreditReport` | new-response-field | groupId |  |
| `fetchCreditReport` | new-response-field | gsimId |  |
| `fetchCreditReport` | new-response-field | loanExternalId |  |
| `fetchCreditReport` | new-response-field | loanId |  |
| `fetchCreditReport` | new-response-field | officeId |  |
| `fetchCreditReport` | new-response-field | productId |  |
| `fetchCreditReport` | new-response-field | resourceExternalId |  |
| `fetchCreditReport` | new-response-field | resourceId |  |
| `fetchCreditReport` | new-response-field | resourceIdentifier |  |
| `fetchCreditReport` | new-response-field | rollbackTransaction |  |
| `fetchCreditReport` | new-response-field | savingsId |  |
| `fetchCreditReport` | new-response-field | subResourceExternalId |  |
| `fetchCreditReport` | new-response-field | subResourceId |  |
| `fetchCreditReport` | new-response-field | subResources |  |
| `fetchCreditReport` | new-response-field | transactionId |  |
| `fetchMappingByLoanProductId` | new-response-field | active |  |
| `fetchMappingByLoanProductId` | new-response-field | alias |  |
| `fetchMappingByLoanProductId` | new-response-field | creditbureauLoanProductMappingId |  |
| `fetchMappingByLoanProductId` | new-response-field | creditbureauSummary |  |
| `fetchMappingByLoanProductId` | new-response-field | isCreditCheckMandatory |  |
| `fetchMappingByLoanProductId` | new-response-field | loanProductId |  |
| `fetchMappingByLoanProductId` | new-response-field | loanProductName |  |
| `fetchMappingByLoanProductId` | new-response-field | organisationCreditBureauId |  |
| `fetchMappingByLoanProductId` | new-response-field | skipCrediCheckInFailure |  |
| `fetchMappingByLoanProductId` | new-response-field | stalePeriod |  |
| `generateCollectionSheet` | new-request-field | bulkRepaymentTransactions |  |
| `generateCollectionSheet` | new-request-field | bulkSavingsDueTransactions |  |
| `generateCollectionSheet` | new-request-field | note |  |
| `generateCollectionSheet` | new-request-field | staffId |  |
| `getAccountByIdentifier` | new-response-field | subResources |  |
| `getAccountByIdentifier_1` | new-response-field | subResources |  |
| `getAccountDetails` | new-response-field | accountBalance |  |
| `getAccountDetails` | new-response-field | accountId |  |
| `getAccountDetails` | new-response-field | accountType |  |
| `getAccountDetails` | new-response-field | activatedOn |  |
| `getAccountDetails` | new-response-field | availableBalance |  |
| `getAccountDetails` | new-response-field | balanceOn |  |
| `getAccountDetails` | new-response-field | currency |  |
| `getAccountDetails` | new-response-field | depositType |  |
| `getAccountDetails` | new-response-field | identifiers |  |
| `getAccountDetails` | new-response-field | productName |  |
| `getAccountDetails` | new-response-field | savingProductId |  |
| `getAccountDetails` | new-response-field | shortProductName |  |
| `getAccountDetails` | new-response-field | status |  |
| `getAccountDetails` | new-response-field | statusUpdateOn |  |
| `getAccountDetails` | new-response-field | subResources |  |
| `getAccountDetails` | new-response-field | subStatus |  |
| `getAccountDetails` | new-response-field | withdrawnOn |  |
| `getAccountIdentifiers` | new-response-field | identifiers |  |
| `getAccountIdentifiers` | new-response-field | subResources |  |
| `getAccountTransactions` | new-response-field | subResources |  |
| `getClientKyc` | new-response-field | subResources |  |
| `getDatatable` | new-response-field | entitySubType |  |
| `getDocument` | new-response-field | expiryDate |  |
| `getDocument` | new-response-field | issuanceDate |  |
| `getInternalClientAuditFields` | new-response-field | createdBy |  |
| `getInternalClientAuditFields` | new-response-field | createdDate |  |
| `getInternalClientAuditFields` | new-response-field | lastModifiedBy |  |
| `getInternalClientAuditFields` | new-response-field | lastModifiedDate |  |
| `getLoanCollateral` | new-response-field | name |  |
| `getLoanCollateral` | new-response-field | pctToBase |  |
| `getLoanCollateral` | new-response-field | unitPrice |  |
| `getPostDatedCheck` | new-response-field | accountNo |  |
| `getPostDatedCheck` | new-response-field | amount |  |
| `getPostDatedCheck` | new-response-field | date |  |
| `getPostDatedCheck` | new-response-field | id |  |
| `getPostDatedCheck` | new-response-field | installmentId |  |
| `getPostDatedCheck` | new-response-field | name |  |
| `getQuote` | new-response-field | subResources |  |
| `getTransactionRequest` | new-response-field | subResources |  |
| `getTransfer` | new-response-field | subResources |  |
| `handleCommandClient` | new-request-field | staffId |  |
| `handleCommandClient` | new-response-field | changes |  |
| `handleCommandClientByExternalId` | new-request-field | staffId |  |
| `handleCommandClientByExternalId` | new-response-field | changes |  |
| `handleCommandsCenter` | new-request-field | groupMembers |  |
| `handleCommandsCenter` | new-response-field | changes |  |
| `handleCommandsCenter` | new-response-field | groupId |  |
| `handleCommandsCenter` | new-response-field | officeId |  |
| `handleCommandsFixedDepositAccount` | new-request-field | activatedOnDate |  |
| `handleCommandsFixedDepositAccount` | new-request-field | approvedOnDate |  |
| `handleCommandsFixedDepositAccount` | new-request-field | closedOnDate |  |
| `handleCommandsFixedDepositAccount` | new-request-field | dateFormat |  |
| `handleCommandsFixedDepositAccount` | new-request-field | locale |  |
| `handleCommandsFixedDepositAccount` | new-request-field | note |  |
| `handleCommandsFixedDepositAccount` | new-request-field | onAccountClosureId |  |
| `handleCommandsFixedDepositAccount` | new-request-field | rejectedOnDate |  |
| `handleCommandsFixedDepositAccount` | new-request-field | toSavingsAccountId |  |
| `handleCommandsFixedDepositAccount` | new-request-field | transferDescription |  |
| `handleCommandsFixedDepositAccount` | new-request-field | withdrawnOnDate |  |
| `handleCommandsGlimLoan` | new-request-field | approvalFormData |  |
| `handleCommandsGlimLoan` | new-request-field | downPaymentFeeAmount |  |
| `handleCommandsGlimLoan` | new-request-field | glimPrincipal |  |
| `handleCommandsGlimLoan` | new-request-field | netDisbursalAmount |  |
| `handleCommandsGlimLoan` | new-request-field | postDatedChecks |  |
| `handleCommandsGlimLoan` | new-request-field | skipDownPaymentFee |  |
| `handleCommandsGlimLoan` | new-request-field | transactionDate |  |
| `handleCommandsGlimLoan` | new-response-field | subResources |  |
| `handleCommandsGroup` | new-request-field | activationDate |  |
| `handleCommandsGroup` | new-request-field | clientMembers |  |
| `handleCommandsGroup` | new-request-field | dateFormat |  |
| `handleCommandsGroup` | new-request-field | inheritStaffForClientAccounts |  |
| `handleCommandsGroup` | new-request-field | locale |  |
| `handleCommandsGroup` | new-request-field | staffId |  |
| `handleCommandsGroup` | new-response-field | changes |  |
| `handleCommandsGroup` | new-response-field | groupId |  |
| `handleCommandsGroup` | new-response-field | officeId |  |
| `handleCommandsLoan` | new-request-field | approvalFormData |  |
| `handleCommandsLoan` | new-request-field | downPaymentFeeAmount |  |
| `handleCommandsLoan` | new-request-field | glimPrincipal |  |
| `handleCommandsLoan` | new-request-field | netDisbursalAmount |  |
| `handleCommandsLoan` | new-request-field | postDatedChecks |  |
| `handleCommandsLoan` | new-request-field | skipDownPaymentFee |  |
| `handleCommandsLoan` | new-request-field | transactionDate |  |
| `handleCommandsLoan` | new-response-field | subResources |  |
| `handleCommandsLoanByExternalId` | new-request-field | approvalFormData |  |
| `handleCommandsLoanByExternalId` | new-request-field | downPaymentFeeAmount |  |
| `handleCommandsLoanByExternalId` | new-request-field | glimPrincipal |  |
| `handleCommandsLoanByExternalId` | new-request-field | netDisbursalAmount |  |
| `handleCommandsLoanByExternalId` | new-request-field | postDatedChecks |  |
| `handleCommandsLoanByExternalId` | new-request-field | skipDownPaymentFee |  |
| `handleCommandsLoanByExternalId` | new-request-field | transactionDate |  |
| `handleCommandsLoanByExternalId` | new-response-field | subResources |  |
| `handleCommandsLoanSchedule` | new-request-field | dateFormat |  |
| `handleCommandsLoanSchedule` | new-request-field | exceptions |  |
| `handleCommandsLoanSchedule` | new-request-field | locale |  |
| `handleCommandsLoanSchedule` | new-response-field | periods |  |
| `handleCommandsLoanTransaction` | new-request-field | feeRefundCalculation |  |
| `handleCommandsLoanTransaction` | new-response-field | subResources |  |
| `handleCommandsLoanTransactionByLoanExternalId` | new-request-field | feeRefundCalculation |  |
| `handleCommandsLoanTransactionByLoanExternalId` | new-response-field | subResources |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | activatedOnDate |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | approvedOnDate |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | closedOnDate |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | dateFormat |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | locale |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | note |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | onAccountClosureId |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | rejectedOnDate |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | toSavingsAccountId |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | transferDescription |  |
| `handleCommandsRecurringDepositAccount` | new-request-field | withdrawnOnDate |  |
| `handleCommandsSavingsAccount` | new-request-field | note |  |
| `handleCommandsSavingsAccount` | new-request-field | postInterestValidationOnClosure |  |
| `handleCommandsSavingsAccount` | new-request-field | reasonForBlock |  |
| `handleCommandsSavingsAccountByExternalId` | new-request-field | note |  |
| `handleCommandsSavingsAccountByExternalId` | new-request-field | postInterestValidationOnClosure |  |
| `handleCommandsSavingsAccountByExternalId` | new-request-field | reasonForBlock |  |
| `handleCommandsShareAccount` | new-request-field | accountNumber |  |
| `handleCommandsShareAccount` | new-request-field | activatedDate |  |
| `handleCommandsShareAccount` | new-request-field | approvedDate |  |
| `handleCommandsShareAccount` | new-request-field | bankNumber |  |
| `handleCommandsShareAccount` | new-request-field | checkNumber |  |
| `handleCommandsShareAccount` | new-request-field | closedDate |  |
| `handleCommandsShareAccount` | new-request-field | dateFormat |  |
| `handleCommandsShareAccount` | new-request-field | locale |  |
| `handleCommandsShareAccount` | new-request-field | note |  |
| `handleCommandsShareAccount` | new-request-field | paymentTypeId |  |
| `handleCommandsShareAccount` | new-request-field | receiptNumber |  |
| `handleCommandsShareAccount` | new-request-field | routingCode |  |
| `handleCommandsSmsCampaign` | new-request-field | activationDate |  |
| `handleCommandsSmsCampaign` | new-request-field | closureDate |  |
| `handleCommandsSmsCampaign` | new-request-field | dateFormat |  |
| `handleCommandsSmsCampaign` | new-request-field | locale |  |
| `handleCommandsSmsCampaign` | new-response-field | subResources |  |
| `handleGSIMCommands` | new-request-field | activatedOnDate |  |
| `handleGSIMCommands` | new-request-field | approvedOnDate |  |
| `handleGSIMCommands` | new-request-field | closedOnDate |  |
| `handleGSIMCommands` | new-request-field | dateFormat |  |
| `handleGSIMCommands` | new-request-field | locale |  |
| `handleGSIMCommands` | new-request-field | note |  |
| `handleGSIMCommands` | new-request-field | postInterestValidationOnClosure |  |
| `handleGSIMCommands` | new-request-field | reasonForBlock |  |
| `handleGSIMCommands` | new-request-field | rejectedOnDate |  |
| `handleGSIMCommands` | new-request-field | withdrawBalance |  |
| `handleGSIMCommands` | new-request-field | withdrawnOnDate |  |
| `handleGSIMCommands` | new-response-field | changes |  |
| `handleGSIMCommands` | new-response-field | clientId |  |
| `handleGSIMCommands` | new-response-field | officeId |  |
| `handleGSIMCommands` | new-response-field | resourceId |  |
| `loanRepayment` | new-request-field | accountNumber |  |
| `loanRepayment` | new-request-field | bankNumber |  |
| `loanRepayment` | new-request-field | chargeOffReasonId |  |
| `loanRepayment` | new-request-field | checkNumber |  |
| `loanRepayment` | new-request-field | classificationId |  |
| `loanRepayment` | new-request-field | dateFormat |  |
| `loanRepayment` | new-request-field | dueDate |  |
| `loanRepayment` | new-request-field | externalId |  |
| `loanRepayment` | new-request-field | feeRefundCalculation |  |
| `loanRepayment` | new-request-field | frequencyNumber |  |
| `loanRepayment` | new-request-field | frequencyType |  |
| `loanRepayment` | new-request-field | interestRefundCalculation |  |
| `loanRepayment` | new-request-field | loanChargeId |  |
| `loanRepayment` | new-request-field | locale |  |
| `loanRepayment` | new-request-field | note |  |
| `loanRepayment` | new-request-field | numberOfInstallments |  |
| `loanRepayment` | new-request-field | paymentTypeId |  |
| `loanRepayment` | new-request-field | reAgeInterestHandling |  |
| `loanRepayment` | new-request-field | reAmortizationInterestHandling |  |
| `loanRepayment` | new-request-field | reasonCodeValueId |  |
| `loanRepayment` | new-request-field | receiptNumber |  |
| `loanRepayment` | new-request-field | reversalExternalId |  |
| `loanRepayment` | new-request-field | routingCode |  |
| `loanRepayment` | new-request-field | startDate |  |
| `loanRepayment` | new-request-field | transactionAmount |  |
| `loanRepayment` | new-request-field | transactionDate |  |
| `loanRepayment` | new-request-field | writeoffReasonId |  |
| `loanRepayment` | new-response-field | changes |  |
| `loanRepayment` | new-response-field | clientId |  |
| `loanRepayment` | new-response-field | commandId |  |
| `loanRepayment` | new-response-field | creditBureauReportData |  |
| `loanRepayment` | new-response-field | externalIdOrNull |  |
| `loanRepayment` | new-response-field | glimId |  |
| `loanRepayment` | new-response-field | groupId |  |
| `loanRepayment` | new-response-field | gsimId |  |
| `loanRepayment` | new-response-field | loanExternalId |  |
| `loanRepayment` | new-response-field | loanId |  |
| `loanRepayment` | new-response-field | officeId |  |
| `loanRepayment` | new-response-field | productId |  |
| `loanRepayment` | new-response-field | resourceExternalId |  |
| `loanRepayment` | new-response-field | resourceId |  |
| `loanRepayment` | new-response-field | resourceIdentifier |  |
| `loanRepayment` | new-response-field | rollbackTransaction |  |
| `loanRepayment` | new-response-field | savingsId |  |
| `loanRepayment` | new-response-field | subResourceExternalId |  |
| `loanRepayment` | new-response-field | subResourceId |  |
| `loanRepayment` | new-response-field | subResources |  |
| `loanRepayment` | new-response-field | transactionId |  |
| `modifyWorkingCapitalLoanApplicationByExternalId` | new-request-field | paymentAmount |  |
| `modifyWorkingCapitalLoanApplicationById` | new-request-field | paymentAmount |  |
| `newOfficeTransactionDetails` | new-response-field | allowedOffices |  |
| `newOfficeTransactionDetails` | new-response-field | currency |  |
| `newOfficeTransactionDetails` | new-response-field | currencyOptions |  |
| `newOfficeTransactionDetails` | new-response-field | description |  |
| `newOfficeTransactionDetails` | new-response-field | fromOfficeId |  |
| `newOfficeTransactionDetails` | new-response-field | fromOfficeName |  |
| `newOfficeTransactionDetails` | new-response-field | id |  |
| `newOfficeTransactionDetails` | new-response-field | toOfficeId |  |
| `newOfficeTransactionDetails` | new-response-field | toOfficeName |  |
| `newOfficeTransactionDetails` | new-response-field | transactionAmount |  |
| `newOfficeTransactionDetails` | new-response-field | transactionDate |  |
| `payOrWaiveClientCharge` | new-request-field | savingsAccountId |  |
| `payOrWaiveClientCharge` | new-response-field | savingsId |  |
| `payOrWaiveClientCharge` | new-response-field | subResourceExternalId |  |
| `performTransfer` | new-response-field | subResources |  |
| `refundByTransfer` | new-request-field | accountNumber |  |
| `refundByTransfer` | new-request-field | bankNumber |  |
| `refundByTransfer` | new-request-field | checkNumber |  |
| `refundByTransfer` | new-request-field | paymentTypeId |  |
| `refundByTransfer` | new-request-field | receiptNumber |  |
| `refundByTransfer` | new-request-field | routingCode |  |
| `refundByTransfer` | new-request-field | transferTime |  |
| `registerAccountIdentifier` | new-response-field | subResources |  |
| `registerAccountIdentifier_1` | new-response-field | subResources |  |
| `requestToken` | new-response-field | deliveryMethod |  |
| `requestToken` | new-response-field | extendedAccessToken |  |
| `requestToken` | new-response-field | requestTime |  |
| `requestToken` | new-response-field | tokenLiveTimeInSec |  |
| `retreive` | new-response-field | glAccountOptions |  |
| `retreiveAccount` | new-response-field | assetHeaderAccountOptions |  |
| `retreiveAccount` | new-response-field | equityHeaderAccountOptions |  |
| `retreiveAccount` | new-response-field | expenseHeaderAccountOptions |  |
| `retreiveAccount` | new-response-field | incomeHeaderAccountOptions |  |
| `retreiveAccount` | new-response-field | liabilityHeaderAccountOptions |  |
| `retrieveAll_4` | new-response-field | access-token-live-time |  |
| `retrieveAll_4` | new-response-field | access-token-live-time-extended |  |
| `retrieveAll_4` | new-response-field | otp-delivery-email-body |  |
| `retrieveAll_4` | new-response-field | otp-delivery-email-enable |  |
| `retrieveAll_4` | new-response-field | otp-delivery-email-subject |  |
| `retrieveAll_4` | new-response-field | otp-delivery-sms-enable |  |
| `retrieveAll_4` | new-response-field | otp-delivery-sms-provider |  |
| `retrieveAll_4` | new-response-field | otp-delivery-sms-text |  |
| `retrieveAll_4` | new-response-field | otp-token-length |  |
| `retrieveAll_4` | new-response-field | otp-token-live-time |  |
| `retrieveAllDepositAccountOnHoldFundTransactions` | new-response-field | pageItems |  |
| `retrieveAllDepositAccountOnHoldFundTransactions` | new-response-field | totalFilteredRecords |  |
| `retrieveAllShareDividends` | new-response-field | pageItems |  |
| `retrieveAllShareDividends` | new-response-field | totalFilteredRecords |  |
| `retrieveAmortizationSchedule` | new-response-field | annualEir |  |
| `retrieveAmortizationSchedule` | new-response-field | paymentAmount |  |
| `retrieveAmortizationSchedule` | new-response-field | paymentAmountCalculationStrategy |  |
| `retrieveAuditEntry` | new-response-field | actionName |  |
| `retrieveAuditEntry` | new-response-field | checkedOnDate |  |
| `retrieveAuditEntry` | new-response-field | checker |  |
| `retrieveAuditEntry` | new-response-field | clientId |  |
| `retrieveAuditEntry` | new-response-field | clientName |  |
| `retrieveAuditEntry` | new-response-field | commandAsJson |  |
| `retrieveAuditEntry` | new-response-field | entityName |  |
| `retrieveAuditEntry` | new-response-field | groupId |  |
| `retrieveAuditEntry` | new-response-field | groupLevelName |  |
| `retrieveAuditEntry` | new-response-field | groupName |  |
| `retrieveAuditEntry` | new-response-field | id |  |
| `retrieveAuditEntry` | new-response-field | ip |  |
| `retrieveAuditEntry` | new-response-field | loanAccountNo |  |
| `retrieveAuditEntry` | new-response-field | loanExternalId |  |
| `retrieveAuditEntry` | new-response-field | loanId |  |
| `retrieveAuditEntry` | new-response-field | madeOnDate |  |
| `retrieveAuditEntry` | new-response-field | maker |  |
| `retrieveAuditEntry` | new-response-field | officeId |  |
| `retrieveAuditEntry` | new-response-field | officeName |  |
| `retrieveAuditEntry` | new-response-field | processingResult |  |
| `retrieveAuditEntry` | new-response-field | productId |  |
| `retrieveAuditEntry` | new-response-field | resourceExternalId |  |
| `retrieveAuditEntry` | new-response-field | resourceId |  |
| `retrieveAuditEntry` | new-response-field | savingsAccountId |  |
| `retrieveAuditEntry` | new-response-field | savingsAccountNo |  |
| `retrieveAuditEntry` | new-response-field | submittedClientId |  |
| `retrieveAuditEntry` | new-response-field | submittedGroupId |  |
| `retrieveAuditEntry` | new-response-field | submittedLoanExternalId |  |
| `retrieveAuditEntry` | new-response-field | submittedLoanId |  |
| `retrieveAuditEntry` | new-response-field | submittedOfficeId |  |
| `retrieveAuditEntry` | new-response-field | submittedProductId |  |
| `retrieveAuditEntry` | new-response-field | submittedResourceExternalId |  |
| `retrieveAuditEntry` | new-response-field | submittedResourceId |  |
| `retrieveAuditEntry` | new-response-field | submittedSavingsAccountId |  |
| `retrieveAuditEntry` | new-response-field | submittedSubresourceExternalId |  |
| `retrieveAuditEntry` | new-response-field | submittedSubresourceId |  |
| `retrieveAuditEntry` | new-response-field | submittedTransactionId |  |
| `retrieveAuditEntry` | new-response-field | subresourceExternalId |  |
| `retrieveAuditEntry` | new-response-field | subresourceId |  |
| `retrieveAuditEntry` | new-response-field | transactionId |  |
| `retrieveAuditEntry` | new-response-field | url |  |
| `retrieveClientTransaction` | new-response-field | clientChargeId |  |
| `retrieveClientTransaction` | new-response-field | savingsAccountId |  |
| `retrieveClientTransaction` | new-response-field | savingsTransactionId |  |
| `retrieveClientTransactionByClientAndTransactionExternalId` | new-response-field | clientChargeId |  |
| `retrieveClientTransactionByClientAndTransactionExternalId` | new-response-field | savingsAccountId |  |
| `retrieveClientTransactionByClientAndTransactionExternalId` | new-response-field | savingsTransactionId |  |
| `retrieveClientTransactionByClientExternalId` | new-response-field | clientChargeId |  |
| `retrieveClientTransactionByClientExternalId` | new-response-field | savingsAccountId |  |
| `retrieveClientTransactionByClientExternalId` | new-response-field | savingsTransactionId |  |
| `retrieveClientTransactionByTransactionExternalId` | new-response-field | clientChargeId |  |
| `retrieveClientTransactionByTransactionExternalId` | new-response-field | savingsAccountId |  |
| `retrieveClientTransactionByTransactionExternalId` | new-response-field | savingsTransactionId |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | accountingMappingOptions |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | enableChargeAmortization |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | externalId |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | firstRepaymentDayOfMonth |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | graceOnArrearsAgeing |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | graceOnInterestPayment |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | graceOnPrincipalPayment |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | monthEndDueDateStrategy |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | secondRepaymentDayOfMonth |  |
| `retrieveLoanProductDetailsByExternalId` | new-response-field | supportedFeeRefundTypes |  |
| `retrieveNewAccountDetails` | new-response-field | incomeHeaderAccountOptions |  |
| `retrieveOneAccountTransfer` | new-response-field | paymentDetailData |  |
| `retrieveOneAccountTransfer` | new-response-field | transferTime |  |
| `retrieveOneByName` | new-response-field | allowedValues |  |
| `retrieveOneByName` | new-response-field | multipleValuesAllowed |  |
| `retrieveOneCenter` | new-response-field | accountNo |  |
| `retrieveOneCenter` | new-response-field | activationDate |  |
| `retrieveOneCenter` | new-response-field | externalId |  |
| `retrieveOneCenter` | new-response-field | groupMembers |  |
| `retrieveOneCenter` | new-response-field | staffId |  |
| `retrieveOneCenter` | new-response-field | staffName |  |
| `retrieveOneCharge` | new-response-field | accountMappingForChargeConfig |  |
| `retrieveOneCharge` | new-response-field | amortizationCalculationType |  |
| `retrieveOneCharge` | new-response-field | amortizationCalculationTypeOptions |  |
| `retrieveOneCharge` | new-response-field | amortizationDays |  |
| `retrieveOneCharge` | new-response-field | amortizationIncomeType |  |
| `retrieveOneCharge` | new-response-field | amortizationIncomeTypeOptions |  |
| `retrieveOneCharge` | new-response-field | amortizationPeriodType |  |
| `retrieveOneCharge` | new-response-field | amortizationPeriodTypeOptions |  |
| `retrieveOneCharge` | new-response-field | assetAccountOptions |  |
| `retrieveOneCharge` | new-response-field | chargeAppliesToOptions |  |
| `retrieveOneCharge` | new-response-field | chargeCalculationTypeOptions |  |
| `retrieveOneCharge` | new-response-field | chargePaymetModeOptions |  |
| `retrieveOneCharge` | new-response-field | chargeTimeTypeOptions |  |
| `retrieveOneCharge` | new-response-field | clientChargeCalculationTypeOptions |  |
| `retrieveOneCharge` | new-response-field | clientChargeTimeTypeOptions |  |
| `retrieveOneCharge` | new-response-field | currencyOptions |  |
| `retrieveOneCharge` | new-response-field | expenseAccountOptions |  |
| `retrieveOneCharge` | new-response-field | feeFrequency |  |
| `retrieveOneCharge` | new-response-field | feeFrequencyOptions |  |
| `retrieveOneCharge` | new-response-field | feeInterval |  |
| `retrieveOneCharge` | new-response-field | feeOnMonthDay |  |
| `retrieveOneCharge` | new-response-field | freeWithdrawal |  |
| `retrieveOneCharge` | new-response-field | freeWithdrawalChargeFrequency |  |
| `retrieveOneCharge` | new-response-field | incomeOrLiabilityAccount |  |
| `retrieveOneCharge` | new-response-field | incomeOrLiabilityAccountOptions |  |
| `retrieveOneCharge` | new-response-field | isPaymentType |  |
| `retrieveOneCharge` | new-response-field | loanChargeCalculationTypeOptions |  |
| `retrieveOneCharge` | new-response-field | loanChargeTimeTypeOptions |  |
| `retrieveOneCharge` | new-response-field | overdueInstallmentCharge |  |
| `retrieveOneCharge` | new-response-field | paymentTypeOptions |  |
| `retrieveOneCharge` | new-response-field | restartFrequency |  |
| `retrieveOneCharge` | new-response-field | restartFrequencyEnum |  |
| `retrieveOneCharge` | new-response-field | savingsChargeCalculationTypeOptions |  |
| `retrieveOneCharge` | new-response-field | savingsChargeTimeTypeOptions |  |
| `retrieveOneCharge` | new-response-field | shareChargeCalculationTypeOptions |  |
| `retrieveOneCharge` | new-response-field | shareChargeTimeTypeOptions |  |
| `retrieveOneCharge` | new-response-field | taxGroupOptions |  |
| `retrieveOneClient` | new-response-field | clientNonPersonDetails |  |
| `retrieveOneClient` | new-response-field | staffId |  |
| `retrieveOneClientByExternalId` | new-response-field | clientNonPersonDetails |  |
| `retrieveOneClientByExternalId` | new-response-field | staffId |  |
| `retrieveOneClientIdentifier` | new-response-field | expiryDate |  |
| `retrieveOneClientIdentifier` | new-response-field | issuanceDate |  |
| `retrieveOneEmail` | new-response-field | campaignName |  |
| `retrieveOneEmail` | new-response-field | clientId |  |
| `retrieveOneEmail` | new-response-field | emailAddress |  |
| `retrieveOneEmail` | new-response-field | emailAttachmentFileFormat |  |
| `retrieveOneEmail` | new-response-field | emailAttachmentFileFormatOptions |  |
| `retrieveOneEmail` | new-response-field | emailMessage |  |
| `retrieveOneEmail` | new-response-field | emailSubject |  |
| `retrieveOneEmail` | new-response-field | errorMessage |  |
| `retrieveOneEmail` | new-response-field | groupId |  |
| `retrieveOneEmail` | new-response-field | id |  |
| `retrieveOneEmail` | new-response-field | sentDate |  |
| `retrieveOneEmail` | new-response-field | staffId |  |
| `retrieveOneEmail` | new-response-field | status |  |
| `retrieveOneEmail` | new-response-field | stretchyReport |  |
| `retrieveOneEmail` | new-response-field | stretchyReportParamDateOptions |  |
| `retrieveOneEmail` | new-response-field | stretchyReportParamMap |  |
| `retrieveOneFixedDepositAccount` | new-response-field | isRateChartOverridden |  |
| `retrieveOneFixedDepositAccount` | new-response-field | nominalAnnualInterestRate |  |
| `retrieveOneFixedDepositAccount` | new-response-field | preClosurePenalInterest |  |
| `retrieveOneFixedDepositProduct` | new-response-field | accountingMappingOptions |  |
| `retrieveOneFixedDepositProduct` | new-response-field | closeDate |  |
| `retrieveOneFixedDepositProduct` | new-response-field | startDate |  |
| `retrieveOneFixedDepositProduct` | new-response-field | status |  |
| `retrieveOneGLClosure` | new-response-field | allowedOffices |  |
| `retrieveOneGlobalConfiguration` | new-response-field | allowedValues |  |
| `retrieveOneGlobalConfiguration` | new-response-field | multipleValuesAllowed |  |
| `retrieveOneGroup` | new-response-field | accountNo |  |
| `retrieveOneGroup` | new-response-field | active |  |
| `retrieveOneGroup` | new-response-field | clientMembers |  |
| `retrieveOneGroup` | new-response-field | staffId |  |
| `retrieveOneHoliday` | new-response-field | description |  |
| `retrieveOneHoliday` | new-response-field | reschedulingType |  |
| `retrieveOneLoan` | new-response-field | collateral |  |
| `retrieveOneLoan` | new-response-field | daysInYearCustomStrategy |  |
| `retrieveOneLoan` | new-response-field | firstRepaymentDayOfMonth |  |
| `retrieveOneLoan` | new-response-field | isNPA |  |
| `retrieveOneLoan` | new-response-field | monthEndDueDateStrategy |  |
| `retrieveOneLoan` | new-response-field | secondRepaymentDayOfMonth |  |
| `retrieveOneLoan` | new-response-field | subStatus |  |
| `retrieveOneLoanByExternalId` | new-response-field | collateral |  |
| `retrieveOneLoanByExternalId` | new-response-field | daysInYearCustomStrategy |  |
| `retrieveOneLoanByExternalId` | new-response-field | firstRepaymentDayOfMonth |  |
| `retrieveOneLoanByExternalId` | new-response-field | isNPA |  |
| `retrieveOneLoanByExternalId` | new-response-field | monthEndDueDateStrategy |  |
| `retrieveOneLoanByExternalId` | new-response-field | secondRepaymentDayOfMonth |  |
| `retrieveOneLoanByExternalId` | new-response-field | subStatus |  |
| `retrieveOneLoanCharge` | new-response-field | loanId |  |
| `retrieveOneLoanChargeByChargeExternalId` | new-response-field | loanId |  |
| `retrieveOneLoanChargeByLoanAndChargeExternalId` | new-response-field | loanId |  |
| `retrieveOneLoanChargeByLoanExternalId` | new-response-field | loanId |  |
| `retrieveOneLoanProduct` | new-response-field | accountingMappingOptions |  |
| `retrieveOneLoanProduct` | new-response-field | enableChargeAmortization |  |
| `retrieveOneLoanProduct` | new-response-field | externalId |  |
| `retrieveOneLoanProduct` | new-response-field | firstRepaymentDayOfMonth |  |
| `retrieveOneLoanProduct` | new-response-field | graceOnArrearsAgeing |  |
| `retrieveOneLoanProduct` | new-response-field | graceOnInterestPayment |  |
| `retrieveOneLoanProduct` | new-response-field | graceOnPrincipalPayment |  |
| `retrieveOneLoanProduct` | new-response-field | monthEndDueDateStrategy |  |
| `retrieveOneLoanProduct` | new-response-field | secondRepaymentDayOfMonth |  |
| `retrieveOneLoanProduct` | new-response-field | supportedFeeRefundTypes |  |
| `retrieveOneLoanTransaction` | new-response-field | feeRefundCalculation |  |
| `retrieveOneLoanTransactionByExternalId` | new-response-field | feeRefundCalculation |  |
| `retrieveOneLoanTransactionByLoanExternalId` | new-response-field | feeRefundCalculation |  |
| `retrieveOneLoanTransactionByLoanExternalIdAndTransactionExternalId` | new-response-field | feeRefundCalculation |  |
| `retrieveOneOffice` | new-response-field | parentId |  |
| `retrieveOneOffice` | new-response-field | parentName |  |
| `retrieveOneOfficeByExternalId` | new-response-field | parentId |  |
| `retrieveOneOfficeByExternalId` | new-response-field | parentName |  |
| `retrieveOneProvisioningCriteria` | new-response-field | definitions |  |
| `retrieveOneProvisioningCriteria` | new-response-field | glAccounts |  |
| `retrieveOneRecurringDepositAccount` | new-response-field | depositAmount |  |
| `retrieveOneRecurringDepositAccount` | new-response-field | isRateChartOverridden |  |
| `retrieveOneRecurringDepositAccount` | new-response-field | mandatoryRecommendedDepositAmount |  |
| `retrieveOneRecurringDepositAccount` | new-response-field | maturityAmount |  |
| `retrieveOneRecurringDepositAccount` | new-response-field | nominalAnnualInterestRate |  |
| `retrieveOneRecurringDepositAccount` | new-response-field | preClosurePenalInterest |  |
| `retrieveOneRecurringDepositAccount` | new-response-field | recurringFrequency |  |
| `retrieveOneRecurringDepositAccount` | new-response-field | recurringFrequencyType |  |
| `retrieveOneRecurringDepositProduct` | new-response-field | accountingMappingOptions |  |
| `retrieveOneRecurringDepositProduct` | new-response-field | closeDate |  |
| `retrieveOneRecurringDepositProduct` | new-response-field | startDate |  |
| `retrieveOneRecurringDepositProduct` | new-response-field | status |  |
| `retrieveOneRole` | new-response-field | disabled |  |
| `retrieveOneSavingsAccountCharge` | new-response-field | transactions |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | accountCredit |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | accountDebit |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | accountId |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | accountNo |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | accountNumber |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | accrual |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | amount |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | amountOnHold |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | amountRelease |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | annualFee |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | annualFeeAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | balanceEndDate |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | balanceNumberOfDays |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | bankNumber |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | chargeTransaction |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | chargeTransactionAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | chargesPaidByData |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | checkNumber |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | credit |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | cumulativeBalance |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | currency |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | date |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | dateFormat |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | debit |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | deposit |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | depositAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | dividendPayoutAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | endOfBalanceLocalDate |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | entryType |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | externalId |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | feeCharge |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | feeChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | forceTransaction |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | id |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | interestPosting |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | interestPostingAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | interestedPostedAsOn |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | isManualTransaction |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | isOverdraft |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | isReversal |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | lienTransaction |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | locale |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | manualTransaction |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | modifiedId |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | notReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | note |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | originalTransactionId |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | outstandingChargeAmount |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | overdraftAmount |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | overdraftInterestAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | payCharge |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | paymentDetailData |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | paymentTypeId |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | paymentTypeOptions |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | penaltyCharge |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | penaltyChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | reasonForBlock |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | receiptNumber |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | refNo |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | releaseTransactionId |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | reversalTransaction |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | reversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | routingCode |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | rowIndex |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | runningBalance |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | savingsAccountChargesPaid |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | savingsAccountId |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | submittedByUsername |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | submittedOnDate |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | taxDetails |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | transactionAmount |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | transactionDate |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | transactionTime |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | transactionType |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | transfer |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | waiveCharge |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | waiveFeeCharge |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | waiveFeeChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | waivePenaltyCharge |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | waivePenaltyChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | withHoldTaxAndNotReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | withHoldTaxAndReversed |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | withdrawal |  |
| `retrieveOneSavingsAccountTransaction` | new-response-field | withdrawalFeeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | accountCredit |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | accountDebit |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | accountId |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | accountNo |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | accountNumber |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | accrual |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | amount |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | amountOnHold |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | amountRelease |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | annualFee |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | annualFeeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | balanceEndDate |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | balanceNumberOfDays |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | bankNumber |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | chargeTransaction |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | chargeTransactionAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | chargesPaidByData |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | checkNumber |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | credit |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | cumulativeBalance |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | currency |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | date |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | dateFormat |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | debit |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | deposit |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | depositAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | dividendPayoutAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | endOfBalanceLocalDate |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | entryType |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | externalId |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | feeCharge |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | feeChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | forceTransaction |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | id |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | interestPosting |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | interestPostingAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | interestedPostedAsOn |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | isManualTransaction |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | isOverdraft |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | isReversal |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | lienTransaction |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | locale |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | manualTransaction |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | modifiedId |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | notReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | note |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | originalTransactionId |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | outstandingChargeAmount |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | overdraftAmount |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | overdraftInterestAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | payCharge |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | paymentDetailData |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | paymentTypeId |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | paymentTypeOptions |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | penaltyCharge |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | penaltyChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | reasonForBlock |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | receiptNumber |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | refNo |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | releaseTransactionId |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | reversalTransaction |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | reversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | routingCode |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | rowIndex |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | runningBalance |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | savingsAccountChargesPaid |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | savingsAccountId |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | submittedByUsername |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | submittedOnDate |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | taxDetails |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | transactionAmount |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | transactionDate |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | transactionTime |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | transactionType |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | transfer |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | waiveCharge |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | waiveFeeCharge |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | waiveFeeChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | waivePenaltyCharge |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | waivePenaltyChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | withHoldTaxAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | withHoldTaxAndReversed |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | withdrawal |  |
| `retrieveOneSavingsAccountTransactionByExternalId` | new-response-field | withdrawalFeeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | accountCredit |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | accountDebit |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | accountId |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | accountNo |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | accountNumber |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | accrual |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | amount |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | amountOnHold |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | amountRelease |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | annualFee |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | annualFeeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | balanceEndDate |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | balanceNumberOfDays |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | bankNumber |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | chargeTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | chargeTransactionAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | chargesPaidByData |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | checkNumber |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | credit |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | cumulativeBalance |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | currency |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | date |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | dateFormat |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | debit |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | deposit |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | depositAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | dividendPayoutAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | endOfBalanceLocalDate |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | entryType |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | externalId |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | feeCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | feeChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | forceTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | id |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | interestPosting |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | interestPostingAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | interestedPostedAsOn |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | isManualTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | isOverdraft |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | isReversal |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | lienTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | locale |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | manualTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | modifiedId |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | notReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | note |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | originalTransactionId |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | outstandingChargeAmount |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | overdraftAmount |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | overdraftInterestAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | payCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | paymentDetailData |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | paymentTypeId |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | paymentTypeOptions |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | penaltyCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | penaltyChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | reasonForBlock |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | receiptNumber |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | refNo |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | releaseTransactionId |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | reversalTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | reversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | routingCode |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | rowIndex |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | runningBalance |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | savingsAccountChargesPaid |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | savingsAccountId |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | submittedByUsername |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | submittedOnDate |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | taxDetails |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | transactionAmount |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | transactionDate |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | transactionTime |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | transactionType |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | transfer |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | waiveCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | waiveFeeCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | waiveFeeChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | waivePenaltyCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | waivePenaltyChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | withHoldTaxAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | withHoldTaxAndReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | withdrawal |  |
| `retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId` | new-response-field | withdrawalFeeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | accountCredit |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | accountDebit |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | accountId |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | accountNo |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | accountNumber |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | accrual |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | amount |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | amountOnHold |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | amountRelease |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | annualFee |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | annualFeeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | balanceEndDate |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | balanceNumberOfDays |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | bankNumber |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | chargeTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | chargeTransactionAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | chargesPaidByData |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | checkNumber |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | credit |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | cumulativeBalance |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | currency |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | date |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | dateFormat |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | debit |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | deposit |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | depositAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | dividendPayoutAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | endOfBalanceLocalDate |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | entryType |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | externalId |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | feeCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | feeChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | forceTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | id |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | interestPosting |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | interestPostingAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | interestedPostedAsOn |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | isManualTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | isOverdraft |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | isReversal |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | lienTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | locale |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | manualTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | modifiedId |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | notReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | note |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | originalTransactionId |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | outstandingChargeAmount |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | overdraftAmount |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | overdraftInterestAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | payCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | paymentDetailData |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | paymentTypeId |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | paymentTypeOptions |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | penaltyCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | penaltyChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | reasonForBlock |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | receiptNumber |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | refNo |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | releaseTransactionId |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | reversalTransaction |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | reversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | routingCode |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | rowIndex |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | runningBalance |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | savingsAccountChargesPaid |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | savingsAccountId |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | submittedByUsername |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | submittedOnDate |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | taxDetails |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | transactionAmount |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | transactionDate |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | transactionTime |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | transactionType |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | transfer |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | waiveCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | waiveFeeCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | waiveFeeChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | waivePenaltyCharge |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | waivePenaltyChargeAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | withHoldTaxAndNotReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | withHoldTaxAndReversed |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | withdrawal |  |
| `retrieveOneSavingsAccountTransactionBySavingsExternalId` | new-response-field | withdrawalFeeAndNotReversed |  |
| `retrieveOneSavingsProduct` | new-response-field | accountingMappingOptions |  |
| `retrieveOneSavingsProduct` | new-response-field | allowOverdraft |  |
| `retrieveOneSavingsProduct` | new-response-field | daysToDormancy |  |
| `retrieveOneSavingsProduct` | new-response-field | daysToEscheat |  |
| `retrieveOneSavingsProduct` | new-response-field | daysToInactive |  |
| `retrieveOneSavingsProduct` | new-response-field | enforceMinRequiredBalance |  |
| `retrieveOneSavingsProduct` | new-response-field | isDormancyTrackingActive |  |
| `retrieveOneSavingsProduct` | new-response-field | lienAllowed |  |
| `retrieveOneSavingsProduct` | new-response-field | lockinPeriodFrequency |  |
| `retrieveOneSavingsProduct` | new-response-field | lockinPeriodFrequencyType |  |
| `retrieveOneSavingsProduct` | new-response-field | maxAllowedLienLimit |  |
| `retrieveOneSavingsProduct` | new-response-field | minBalanceForInterestCalculation |  |
| `retrieveOneSavingsProduct` | new-response-field | minOverdraftForInterestCalculation |  |
| `retrieveOneSavingsProduct` | new-response-field | minRequiredBalance |  |
| `retrieveOneSavingsProduct` | new-response-field | minRequiredOpeningBalance |  |
| `retrieveOneSavingsProduct` | new-response-field | nominalAnnualInterestRateOverdraft |  |
| `retrieveOneSavingsProduct` | new-response-field | overdraftLimit |  |
| `retrieveOneSavingsProduct` | new-response-field | taxGroup |  |
| `retrieveOneSavingsProduct` | new-response-field | withHoldTax |  |
| `retrieveOneShareDividend` | new-response-field | pageItems |  |
| `retrieveOneShareDividend` | new-response-field | totalFilteredRecords |  |
| `retrieveOneStandingInstruction` | new-response-field | lastRunDate |  |
| `retrieveOneTaxComponent` | new-response-field | debitAccount |  |
| `retrieveOneTaxComponent` | new-response-field | debitAccountType |  |
| `retrieveOneTaxComponent` | new-response-field | editable |  |
| `retrieveOneTaxGroup` | new-response-field | businessDate |  |
| `retrieveOneTaxGroup` | new-response-field | groupEditable |  |
| `retrieveOneTeller` | new-response-field | description |  |
| `retrieveOneTeller` | new-response-field | endDate |  |
| `retrieveOneWorkingCapitalLoanProduct` | new-response-field | accountingMappingOptions |  |
| `retrieveOneWorkingCapitalLoanProduct` | new-response-field | annualEir |  |
| `retrieveOneWorkingCapitalLoanProduct` | new-response-field | maxAnnualEir |  |
| `retrieveOneWorkingCapitalLoanProduct` | new-response-field | maxPaymentAmount |  |
| `retrieveOneWorkingCapitalLoanProduct` | new-response-field | minAnnualEir |  |
| `retrieveOneWorkingCapitalLoanProduct` | new-response-field | minPaymentAmount |  |
| `retrieveOneWorkingCapitalLoanProduct` | new-response-field | paymentAmount |  |
| `retrieveOneWorkingCapitalLoanProduct` | new-response-field | paymentAmountCalculationStrategy |  |
| `retrieveOneWorkingCapitalLoanProductByExternalId` | new-response-field | accountingMappingOptions |  |
| `retrieveOneWorkingCapitalLoanProductByExternalId` | new-response-field | annualEir |  |
| `retrieveOneWorkingCapitalLoanProductByExternalId` | new-response-field | maxAnnualEir |  |
| `retrieveOneWorkingCapitalLoanProductByExternalId` | new-response-field | maxPaymentAmount |  |
| `retrieveOneWorkingCapitalLoanProductByExternalId` | new-response-field | minAnnualEir |  |
| `retrieveOneWorkingCapitalLoanProductByExternalId` | new-response-field | minPaymentAmount |  |
| `retrieveOneWorkingCapitalLoanProductByExternalId` | new-response-field | paymentAmount |  |
| `retrieveOneWorkingCapitalLoanProductByExternalId` | new-response-field | paymentAmountCalculationStrategy |  |
| `retrieveRolePermissions` | new-response-field | disabled |  |
| `retrieveSavingsAccount` | new-response-field | glAccountIdForIncomeFromInterest |  |
| `retrieveSavingsAccount` | new-response-field | glAccountIdForSavingsReference |  |
| `retrieveSavingsAccountByExternalId` | new-response-field | glAccountIdForIncomeFromInterest |  |
| `retrieveSavingsAccountByExternalId` | new-response-field | glAccountIdForSavingsReference |  |
| `retrieveTemplateAccountTransfer` | new-response-field | transferTime |  |
| `retrieveTemplateById` | new-response-field | entities |  |
| `retrieveTemplateById` | new-response-field | template |  |
| `retrieveTemplateById` | new-response-field | types |  |
| `retrieveTemplateCharge` | new-response-field | amortizationCalculationType |  |
| `retrieveTemplateCharge` | new-response-field | amortizationCalculationTypeOptions |  |
| `retrieveTemplateCharge` | new-response-field | amortizationDays |  |
| `retrieveTemplateCharge` | new-response-field | amortizationIncomeType |  |
| `retrieveTemplateCharge` | new-response-field | amortizationIncomeTypeOptions |  |
| `retrieveTemplateCharge` | new-response-field | amortizationPeriodType |  |
| `retrieveTemplateCharge` | new-response-field | amortizationPeriodTypeOptions |  |
| `retrieveTemplateClient` | new-response-field | clientClassificationOptions |  |
| `retrieveTemplateClient` | new-response-field | clientTypeOptions |  |
| `retrieveTemplateClient` | new-response-field | genderOptions |  |
| `retrieveTemplateClientCharge` | new-response-field | amount |  |
| `retrieveTemplateClientCharge` | new-response-field | amountOutstanding |  |
| `retrieveTemplateClientCharge` | new-response-field | amountPaid |  |
| `retrieveTemplateClientCharge` | new-response-field | amountWaived |  |
| `retrieveTemplateClientCharge` | new-response-field | amountWrittenOff |  |
| `retrieveTemplateClientCharge` | new-response-field | chargeCalculationType |  |
| `retrieveTemplateClientCharge` | new-response-field | chargeId |  |
| `retrieveTemplateClientCharge` | new-response-field | chargeOptions |  |
| `retrieveTemplateClientCharge` | new-response-field | chargeTimeType |  |
| `retrieveTemplateClientCharge` | new-response-field | clientId |  |
| `retrieveTemplateClientCharge` | new-response-field | clientTransactionDatas |  |
| `retrieveTemplateClientCharge` | new-response-field | currency |  |
| `retrieveTemplateClientCharge` | new-response-field | dueDate |  |
| `retrieveTemplateClientCharge` | new-response-field | id |  |
| `retrieveTemplateClientCharge` | new-response-field | inactivationDate |  |
| `retrieveTemplateClientCharge` | new-response-field | isActive |  |
| `retrieveTemplateClientCharge` | new-response-field | isPaid |  |
| `retrieveTemplateClientCharge` | new-response-field | isWaived |  |
| `retrieveTemplateClientCharge` | new-response-field | name |  |
| `retrieveTemplateClientCharge` | new-response-field | penalty |  |
| `retrieveTemplateClientIdentifier` | new-response-field | expiryDate |  |
| `retrieveTemplateClientIdentifier` | new-response-field | issuanceDate |  |
| `retrieveTemplateDetails` | new-response-field | entities |  |
| `retrieveTemplateDetails` | new-response-field | template |  |
| `retrieveTemplateDetails` | new-response-field | types |  |
| `retrieveTemplateEntityDatatableChecks` | new-response-field | statusLoanProduct |  |
| `retrieveTemplateLoan` | new-response-field | daysInYearCustomStrategyOptions |  |
| `retrieveTemplateLoanProduct` | new-response-field | creditAllocationStrategyOptions |  |
| `retrieveTemplateLoanProduct` | new-response-field | daysInYearCustomStrategyOptions |  |
| `retrieveTemplateLoanProduct` | new-response-field | enableChargeAmortization |  |
| `retrieveTemplateLoanProduct` | new-response-field | monthEndDueDateStrategy |  |
| `retrieveTemplateLoanProduct` | new-response-field | monthEndDueDateStrategyOptions |  |
| `retrieveTemplateLoanProduct` | new-response-field | supportedFeeRefundTypes |  |
| `retrieveTemplateLoanProduct` | new-response-field | supportedFeeRefundTypesOptions |  |
| `retrieveTemplateLoanTransaction` | new-response-field | loanRepaymentScheduleInstallments |  |
| `retrieveTemplateLoanTransactionByLoanExternalId` | new-response-field | loanRepaymentScheduleInstallments |  |
| `retrieveTemplateTaxComponent` | new-response-field | editable |  |
| `retrieveTemplateTaxGroup` | new-response-field | businessDate |  |
| `retrieveTemplateTaxGroup` | new-response-field | groupEditable |  |
| `retrieveTemplateWorkingCapitalLoanCharge` | new-response-field | amountWaived |  |
| `retrieveTemplateWorkingCapitalLoanCharge` | new-response-field | amountWrittenOff |  |
| `retrieveTemplateWorkingCapitalLoanChargeByLoanExternalId` | new-response-field | amountWaived |  |
| `retrieveTemplateWorkingCapitalLoanChargeByLoanExternalId` | new-response-field | amountWrittenOff |  |
| `retrieveTemplateWorkingCapitalLoanProduct` | new-response-field | paymentAmountCalculationStrategyOptions |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | annualEir |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | breachEffectiveStartDate |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | chargeOffReason |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | chargedOffOnDate |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | clientOfficeName |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | delinquencyEffectiveStartDate |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | effectivePaymentRate |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | overpaidOnDate |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | paymentAmount |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | paymentAmountCalculationStrategy |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | periodPaymentRateHistory |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | writeOffReason |  |
| `retrieveWorkingCapitalLoanByExternalId` | new-response-field | writtenOffOnDate |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | annualEir |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | breachEffectiveStartDate |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | chargeOffReason |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | chargedOffOnDate |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | clientOfficeName |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | delinquencyEffectiveStartDate |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | effectivePaymentRate |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | overpaidOnDate |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | paymentAmount |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | paymentAmountCalculationStrategy |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | periodPaymentRateHistory |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | writeOffReason |  |
| `retrieveWorkingCapitalLoanById` | new-response-field | writtenOffOnDate |  |
| `retrieveWorkingCapitalLoanCharge` | new-response-field | amountWaived |  |
| `retrieveWorkingCapitalLoanCharge` | new-response-field | amountWrittenOff |  |
| `retrieveWorkingCapitalLoanChargeByChargeExternalId` | new-response-field | amountWaived |  |
| `retrieveWorkingCapitalLoanChargeByChargeExternalId` | new-response-field | amountWrittenOff |  |
| `retrieveWorkingCapitalLoanChargeByLoanAndChargeExternalId` | new-response-field | amountWaived |  |
| `retrieveWorkingCapitalLoanChargeByLoanAndChargeExternalId` | new-response-field | amountWrittenOff |  |
| `retrieveWorkingCapitalLoanChargeByLoanExternalId` | new-response-field | amountWaived |  |
| `retrieveWorkingCapitalLoanChargeByLoanExternalId` | new-response-field | amountWrittenOff |  |
| `retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndExternalTransactionId` | new-response-field | chargePaidByList |  |
| `retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndExternalTransactionId` | new-response-field | externalLoanId |  |
| `retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndExternalTransactionId` | new-response-field | transactionRelations |  |
| `retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndExternalTransactionId` | new-response-field | wcLoanId |  |
| `retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndTransactionId` | new-response-field | chargePaidByList |  |
| `retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndTransactionId` | new-response-field | externalLoanId |  |
| `retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndTransactionId` | new-response-field | transactionRelations |  |
| `retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndTransactionId` | new-response-field | wcLoanId |  |
| `retrieveWorkingCapitalLoanTransactionByExternalTransactionId` | new-response-field | chargePaidByList |  |
| `retrieveWorkingCapitalLoanTransactionByExternalTransactionId` | new-response-field | externalLoanId |  |
| `retrieveWorkingCapitalLoanTransactionByExternalTransactionId` | new-response-field | transactionRelations |  |
| `retrieveWorkingCapitalLoanTransactionByExternalTransactionId` | new-response-field | wcLoanId |  |
| `retrieveWorkingCapitalLoanTransactionById` | new-response-field | chargePaidByList |  |
| `retrieveWorkingCapitalLoanTransactionById` | new-response-field | externalLoanId |  |
| `retrieveWorkingCapitalLoanTransactionById` | new-response-field | transactionRelations |  |
| `retrieveWorkingCapitalLoanTransactionById` | new-response-field | wcLoanId |  |
| `saveCreditReport` | new-response-field | changes |  |
| `saveCreditReport` | new-response-field | clientId |  |
| `saveCreditReport` | new-response-field | commandId |  |
| `saveCreditReport` | new-response-field | creditBureauReportData |  |
| `saveCreditReport` | new-response-field | externalIdOrNull |  |
| `saveCreditReport` | new-response-field | glimId |  |
| `saveCreditReport` | new-response-field | groupId |  |
| `saveCreditReport` | new-response-field | gsimId |  |
| `saveCreditReport` | new-response-field | loanExternalId |  |
| `saveCreditReport` | new-response-field | loanId |  |
| `saveCreditReport` | new-response-field | officeId |  |
| `saveCreditReport` | new-response-field | productId |  |
| `saveCreditReport` | new-response-field | resourceExternalId |  |
| `saveCreditReport` | new-response-field | resourceId |  |
| `saveCreditReport` | new-response-field | resourceIdentifier |  |
| `saveCreditReport` | new-response-field | rollbackTransaction |  |
| `saveCreditReport` | new-response-field | savingsId |  |
| `saveCreditReport` | new-response-field | subResourceExternalId |  |
| `saveCreditReport` | new-response-field | subResourceId |  |
| `saveCreditReport` | new-response-field | subResources |  |
| `saveCreditReport` | new-response-field | transactionId |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | expectedFirstDepositOnDate |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | inMultiplesOfDepositTerm |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | inMultiplesOfDepositTermTypeId |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | interestCalculationDaysInYearType |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | interestCalculationType |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | interestCompoundingPeriodType |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | interestPostingPeriodType |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | isRateChartOverridden |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | lockinPeriodFrequency |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | lockinPeriodFrequencyType |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | maxDepositTerm |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | maxDepositTermTypeId |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | minDepositTerm |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | minDepositTermTypeId |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | monthDayFormat |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | nominalAnnualInterestRate |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | preClosurePenalApplicable |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | preClosurePenalInterest |  |
| `submitApplicationRecurringDepositAccount` | new-request-field | preClosurePenalInterestOnTypeId |  |
| `submitGSIMApplication` | new-request-field | clientArray |  |
| `submitGSIMApplication` | new-request-field | savingsArray |  |
| `submitGSIMApplication` | new-response-field | clientId |  |
| `submitGSIMApplication` | new-response-field | gsimId |  |
| `submitGSIMApplication` | new-response-field | officeId |  |
| `submitGSIMApplication` | new-response-field | resourceId |  |
| `submitGSIMApplication` | new-response-field | savingsId |  |
| `submitSavingsApplication` | new-request-field | datatables |  |
| `submitSavingsApplication` | new-request-field | groupId |  |
| `submitSavingsApplication` | new-request-field | withdrawalFeeForTransfers |  |
| `submitWorkingCapitalLoanApplication` | new-request-field | annualEir |  |
| `submitWorkingCapitalLoanApplication` | new-request-field | datatables |  |
| `submitWorkingCapitalLoanApplication` | new-request-field | paymentAmount |  |
| `transferMoneyFrom` | new-response-field | changes |  |
| `transferMoneyFrom` | new-response-field | clientId |  |
| `transferMoneyFrom` | new-response-field | commandId |  |
| `transferMoneyFrom` | new-response-field | creditBureauReportData |  |
| `transferMoneyFrom` | new-response-field | externalIdOrNull |  |
| `transferMoneyFrom` | new-response-field | glimId |  |
| `transferMoneyFrom` | new-response-field | groupId |  |
| `transferMoneyFrom` | new-response-field | gsimId |  |
| `transferMoneyFrom` | new-response-field | loanExternalId |  |
| `transferMoneyFrom` | new-response-field | loanId |  |
| `transferMoneyFrom` | new-response-field | officeId |  |
| `transferMoneyFrom` | new-response-field | productId |  |
| `transferMoneyFrom` | new-response-field | resourceExternalId |  |
| `transferMoneyFrom` | new-response-field | resourceId |  |
| `transferMoneyFrom` | new-response-field | resourceIdentifier |  |
| `transferMoneyFrom` | new-response-field | rollbackTransaction |  |
| `transferMoneyFrom` | new-response-field | savingsId |  |
| `transferMoneyFrom` | new-response-field | subResourceExternalId |  |
| `transferMoneyFrom` | new-response-field | subResourceId |  |
| `transferMoneyFrom` | new-response-field | subResources |  |
| `transferMoneyFrom` | new-response-field | transactionId |  |
| `update` | new-response-field | subResources |  |
| `updateAccountingRule` | new-request-field | allowMultipleCreditEntries |  |
| `updateAccountingRule` | new-request-field | allowMultipleDebitEntries |  |
| `updateAccountingRule` | new-request-field | creditTags |  |
| `updateAccountingRule` | new-request-field | debitTags |  |
| `updateCalendar` | new-request-field | dateFormat |  |
| `updateCalendar` | new-request-field | description |  |
| `updateCalendar` | new-request-field | duration |  |
| `updateCalendar` | new-request-field | endDate |  |
| `updateCalendar` | new-request-field | firstReminder |  |
| `updateCalendar` | new-request-field | frequency |  |
| `updateCalendar` | new-request-field | interval |  |
| `updateCalendar` | new-request-field | locale |  |
| `updateCalendar` | new-request-field | location |  |
| `updateCalendar` | new-request-field | meetingtime |  |
| `updateCalendar` | new-request-field | newMeetingDate |  |
| `updateCalendar` | new-request-field | presentMeetingDate |  |
| `updateCalendar` | new-request-field | remindById |  |
| `updateCalendar` | new-request-field | repeating |  |
| `updateCalendar` | new-request-field | repeatsOnDay |  |
| `updateCalendar` | new-request-field | repeatsOnDayOfMonth |  |
| `updateCalendar` | new-request-field | repeatsOnLastWeekdayOfMonth |  |
| `updateCalendar` | new-request-field | repeatsOnNthDayOfMonth |  |
| `updateCalendar` | new-request-field | reschedulebasedOnMeetingDates |  |
| `updateCalendar` | new-request-field | secondReminder |  |
| `updateCalendar` | new-request-field | startDate |  |
| `updateCalendar` | new-request-field | timeFormat |  |
| `updateCalendar` | new-request-field | title |  |
| `updateCalendar` | new-request-field | typeId |  |
| `updateCashierForTeller` | new-request-field | hourEndTime |  |
| `updateCashierForTeller` | new-request-field | hourStartTime |  |
| `updateCashierForTeller` | new-request-field | minEndTime |  |
| `updateCashierForTeller` | new-request-field | minStartTime |  |
| `updateCenter` | new-request-field | externalId |  |
| `updateCenter` | new-request-field | staffId |  |
| `updateCharge` | new-request-field | amortizationCalculationType |  |
| `updateCharge` | new-request-field | amortizationDays |  |
| `updateCharge` | new-request-field | amortizationIncomeType |  |
| `updateCharge` | new-request-field | amortizationPeriodType |  |
| `updateCharge` | new-request-field | countFrequencyType |  |
| `updateCharge` | new-request-field | enableFreeWithdrawalCharge |  |
| `updateCharge` | new-request-field | freeWithdrawalFrequency |  |
| `updateCharge` | new-request-field | incomeAccountId |  |
| `updateCharge` | new-request-field | restartCountFrequency |  |
| `updateClient` | new-request-field | mobileNo |  |
| `updateClientAddress` | new-request-field | street |  |
| `updateClientAddress` | new-response-field | clientId |  |
| `updateClientByExternalId` | new-request-field | mobileNo |  |
| `updateClientIdentifier` | new-request-field | dateFormat |  |
| `updateClientIdentifier` | new-request-field | expiryDate |  |
| `updateClientIdentifier` | new-request-field | issuanceDate |  |
| `updateClientIdentifier` | new-request-field | locale |  |
| `updateConfiguration` | new-response-field | resourceIdentifier |  |
| `updateConfiguration_1` | new-request-field | access-token-live-time |  |
| `updateConfiguration_1` | new-request-field | access-token-live-time-extended |  |
| `updateConfiguration_1` | new-request-field | otp-delivery-email-body |  |
| `updateConfiguration_1` | new-request-field | otp-delivery-email-enable |  |
| `updateConfiguration_1` | new-request-field | otp-delivery-email-subject |  |
| `updateConfiguration_1` | new-request-field | otp-delivery-sms-enable |  |
| `updateConfiguration_1` | new-request-field | otp-delivery-sms-provider |  |
| `updateConfiguration_1` | new-request-field | otp-delivery-sms-text |  |
| `updateConfiguration_1` | new-request-field | otp-token-length |  |
| `updateConfiguration_1` | new-request-field | otp-token-live-time |  |
| `updateConfiguration_1` | new-response-field | changes |  |
| `updateCreditBureau` | new-request-field | creditBureauId |  |
| `updateCreditBureau` | new-request-field | isActive |  |
| `updateCreditBureau` | new-response-field | changes |  |
| `updateCreditBureau` | new-response-field | clientId |  |
| `updateCreditBureau` | new-response-field | commandId |  |
| `updateCreditBureau` | new-response-field | creditBureauReportData |  |
| `updateCreditBureau` | new-response-field | externalIdOrNull |  |
| `updateCreditBureau` | new-response-field | glimId |  |
| `updateCreditBureau` | new-response-field | groupId |  |
| `updateCreditBureau` | new-response-field | gsimId |  |
| `updateCreditBureau` | new-response-field | loanExternalId |  |
| `updateCreditBureau` | new-response-field | loanId |  |
| `updateCreditBureau` | new-response-field | officeId |  |
| `updateCreditBureau` | new-response-field | productId |  |
| `updateCreditBureau` | new-response-field | resourceExternalId |  |
| `updateCreditBureau` | new-response-field | resourceId |  |
| `updateCreditBureau` | new-response-field | resourceIdentifier |  |
| `updateCreditBureau` | new-response-field | rollbackTransaction |  |
| `updateCreditBureau` | new-response-field | savingsId |  |
| `updateCreditBureau` | new-response-field | subResourceExternalId |  |
| `updateCreditBureau` | new-response-field | subResourceId |  |
| `updateCreditBureau` | new-response-field | subResources |  |
| `updateCreditBureau` | new-response-field | transactionId |  |
| `updateCreditBureauConfiguration` | new-request-field | configkey |  |
| `updateCreditBureauConfiguration` | new-request-field | value |  |
| `updateCreditBureauConfiguration` | new-response-field | changes |  |
| `updateCreditBureauConfiguration` | new-response-field | clientId |  |
| `updateCreditBureauConfiguration` | new-response-field | commandId |  |
| `updateCreditBureauConfiguration` | new-response-field | creditBureauReportData |  |
| `updateCreditBureauConfiguration` | new-response-field | externalIdOrNull |  |
| `updateCreditBureauConfiguration` | new-response-field | glimId |  |
| `updateCreditBureauConfiguration` | new-response-field | groupId |  |
| `updateCreditBureauConfiguration` | new-response-field | gsimId |  |
| `updateCreditBureauConfiguration` | new-response-field | loanExternalId |  |
| `updateCreditBureauConfiguration` | new-response-field | loanId |  |
| `updateCreditBureauConfiguration` | new-response-field | officeId |  |
| `updateCreditBureauConfiguration` | new-response-field | productId |  |
| `updateCreditBureauConfiguration` | new-response-field | resourceExternalId |  |
| `updateCreditBureauConfiguration` | new-response-field | resourceId |  |
| `updateCreditBureauConfiguration` | new-response-field | resourceIdentifier |  |
| `updateCreditBureauConfiguration` | new-response-field | rollbackTransaction |  |
| `updateCreditBureauConfiguration` | new-response-field | savingsId |  |
| `updateCreditBureauConfiguration` | new-response-field | subResourceExternalId |  |
| `updateCreditBureauConfiguration` | new-response-field | subResourceId |  |
| `updateCreditBureauConfiguration` | new-response-field | subResources |  |
| `updateCreditBureauConfiguration` | new-response-field | transactionId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | changes |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | clientId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | commandId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | creditBureauReportData |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | externalIdOrNull |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | glimId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | groupId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | gsimId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | loanExternalId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | loanId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | officeId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | productId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | resourceExternalId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | resourceId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | resourceIdentifier |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | rollbackTransaction |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | savingsId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | subResourceExternalId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | subResourceId |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | subResources |  |
| `updateCreditBureauLoanProductMapping` | new-response-field | transactionId |  |
| `updateDatatable` | new-request-field | entitySubType |  |
| `updateDatatableEntryOneToMany` | new-response-field | transactionId |  |
| `updateDisbursementDate` | new-request-field | approvedLoanAmount |  |
| `updateDisbursementDate` | new-request-field | dateFormat |  |
| `updateDisbursementDate` | new-request-field | expectedDisbursementDate |  |
| `updateDisbursementDate` | new-request-field | locale |  |
| `updateDisbursementDate` | new-request-field | updatedExpectedDisbursementDate |  |
| `updateDisbursementDate` | new-request-field | updatedPrincipal |  |
| `updateDisbursementDate` | new-response-field | subResources |  |
| `updateDocument` | new-request-field | expiryDate |  |
| `updateDocument` | new-request-field | issuanceDate |  |
| `updateEmail` | new-request-field | emailMessage |  |
| `updateEmail` | new-response-field | changes |  |
| `updateEmail` | new-response-field | clientId |  |
| `updateEmail` | new-response-field | commandId |  |
| `updateEmail` | new-response-field | creditBureauReportData |  |
| `updateEmail` | new-response-field | externalIdOrNull |  |
| `updateEmail` | new-response-field | glimId |  |
| `updateEmail` | new-response-field | groupId |  |
| `updateEmail` | new-response-field | gsimId |  |
| `updateEmail` | new-response-field | loanExternalId |  |
| `updateEmail` | new-response-field | loanId |  |
| `updateEmail` | new-response-field | officeId |  |
| `updateEmail` | new-response-field | productId |  |
| `updateEmail` | new-response-field | resourceExternalId |  |
| `updateEmail` | new-response-field | resourceId |  |
| `updateEmail` | new-response-field | resourceIdentifier |  |
| `updateEmail` | new-response-field | rollbackTransaction |  |
| `updateEmail` | new-response-field | savingsId |  |
| `updateEmail` | new-response-field | subResourceExternalId |  |
| `updateEmail` | new-response-field | subResourceId |  |
| `updateEmail` | new-response-field | subResources |  |
| `updateEmail` | new-response-field | transactionId |  |
| `updateExternalAssetOwnerLoanProductAttribute` | new-response-field | subResources |  |
| `updateFixedDepositAccount` | new-request-field | clientId |  |
| `updateFixedDepositAccount` | new-request-field | dateFormat |  |
| `updateFixedDepositAccount` | new-request-field | depositPeriod |  |
| `updateFixedDepositAccount` | new-request-field | depositPeriodFrequencyId |  |
| `updateFixedDepositAccount` | new-request-field | inMultiplesOfDepositTerm |  |
| `updateFixedDepositAccount` | new-request-field | inMultiplesOfDepositTermTypeId |  |
| `updateFixedDepositAccount` | new-request-field | interestCalculationDaysInYearType |  |
| `updateFixedDepositAccount` | new-request-field | interestCalculationType |  |
| `updateFixedDepositAccount` | new-request-field | interestCompoundingPeriodType |  |
| `updateFixedDepositAccount` | new-request-field | interestPostingPeriodType |  |
| `updateFixedDepositAccount` | new-request-field | isRateChartOverridden |  |
| `updateFixedDepositAccount` | new-request-field | linkAccountId |  |
| `updateFixedDepositAccount` | new-request-field | lockinPeriodFrequency |  |
| `updateFixedDepositAccount` | new-request-field | lockinPeriodFrequencyType |  |
| `updateFixedDepositAccount` | new-request-field | maturityInstructionId |  |
| `updateFixedDepositAccount` | new-request-field | maxDepositTerm |  |
| `updateFixedDepositAccount` | new-request-field | maxDepositTermTypeId |  |
| `updateFixedDepositAccount` | new-request-field | minDepositTerm |  |
| `updateFixedDepositAccount` | new-request-field | minDepositTermTypeId |  |
| `updateFixedDepositAccount` | new-request-field | monthDayFormat |  |
| `updateFixedDepositAccount` | new-request-field | nominalAnnualInterestRate |  |
| `updateFixedDepositAccount` | new-request-field | preClosurePenalApplicable |  |
| `updateFixedDepositAccount` | new-request-field | preClosurePenalInterest |  |
| `updateFixedDepositAccount` | new-request-field | preClosurePenalInterestOnTypeId |  |
| `updateFixedDepositAccount` | new-request-field | productId |  |
| `updateFixedDepositAccount` | new-request-field | submittedOnDate |  |
| `updateFixedDepositAccount` | new-request-field | transferInterestToSavings |  |
| `updateFixedDepositProduct` | new-request-field | closeDate |  |
| `updateFixedDepositProduct` | new-request-field | dateFormat |  |
| `updateFixedDepositProduct` | new-request-field | startDate |  |
| `updateGLAccountMappingFinancialActivityAccount` | new-response-field | changes |  |
| `updateGroup` | new-request-field | activationDate |  |
| `updateGroup` | new-request-field | active |  |
| `updateGroup` | new-request-field | centerId |  |
| `updateGroup` | new-request-field | dateFormat |  |
| `updateGroup` | new-request-field | externalId |  |
| `updateGroup` | new-request-field | groupId |  |
| `updateGroup` | new-request-field | locale |  |
| `updateGroup` | new-request-field | staffId |  |
| `updateGroup` | new-request-field | submittedOnDate |  |
| `updateGsim` | new-request-field | clientId |  |
| `updateGsim` | new-request-field | groupId |  |
| `updateGsim` | new-request-field | productId |  |
| `updateGsim` | new-response-field | clientId |  |
| `updateGsim` | new-response-field | gsimId |  |
| `updateGsim` | new-response-field | officeId |  |
| `updateGsim` | new-response-field | resourceId |  |
| `updateGsim` | new-response-field | savingsId |  |
| `updateGuarantor` | new-response-field | subResources |  |
| `updateJobDetail` | new-request-field | jobId |  |
| `updateJobDetail` | new-response-field | changes |  |
| `updateJobDetail` | new-response-field | resourceId |  |
| `updateJobDetailByShortName` | new-response-field | changes |  |
| `updateJobDetailByShortName` | new-response-field | clientId |  |
| `updateJobDetailByShortName` | new-response-field | commandId |  |
| `updateJobDetailByShortName` | new-response-field | creditBureauReportData |  |
| `updateJobDetailByShortName` | new-response-field | externalIdOrNull |  |
| `updateJobDetailByShortName` | new-response-field | glimId |  |
| `updateJobDetailByShortName` | new-response-field | groupId |  |
| `updateJobDetailByShortName` | new-response-field | gsimId |  |
| `updateJobDetailByShortName` | new-response-field | loanExternalId |  |
| `updateJobDetailByShortName` | new-response-field | loanId |  |
| `updateJobDetailByShortName` | new-response-field | officeId |  |
| `updateJobDetailByShortName` | new-response-field | productId |  |
| `updateJobDetailByShortName` | new-response-field | resourceExternalId |  |
| `updateJobDetailByShortName` | new-response-field | resourceId |  |
| `updateJobDetailByShortName` | new-response-field | resourceIdentifier |  |
| `updateJobDetailByShortName` | new-response-field | rollbackTransaction |  |
| `updateJobDetailByShortName` | new-response-field | savingsId |  |
| `updateJobDetailByShortName` | new-response-field | subResourceExternalId |  |
| `updateJobDetailByShortName` | new-response-field | subResourceId |  |
| `updateJobDetailByShortName` | new-response-field | subResources |  |
| `updateJobDetailByShortName` | new-response-field | transactionId |  |
| `updateLoanApplication` | new-request-field | daysInYearCustomStrategy |  |
| `updateLoanApplication` | new-request-field | firstRepaymentDayOfMonth |  |
| `updateLoanApplication` | new-request-field | monthEndDueDateStrategy |  |
| `updateLoanApplication` | new-request-field | secondRepaymentDayOfMonth |  |
| `updateLoanApplicationByExternalId` | new-request-field | daysInYearCustomStrategy |  |
| `updateLoanApplicationByExternalId` | new-request-field | firstRepaymentDayOfMonth |  |
| `updateLoanApplicationByExternalId` | new-request-field | monthEndDueDateStrategy |  |
| `updateLoanApplicationByExternalId` | new-request-field | secondRepaymentDayOfMonth |  |
| `updateLoanInterestPause` | new-response-field | subResources |  |
| `updateLoanInterestPauseByExternalId` | new-response-field | subResources |  |
| `updateLoanProduct` | new-request-field | enableChargeAmortization |  |
| `updateLoanProduct` | new-request-field | firstRepaymentDayOfMonth |  |
| `updateLoanProduct` | new-request-field | monthEndDueDateStrategy |  |
| `updateLoanProduct` | new-request-field | secondRepaymentDayOfMonth |  |
| `updateLoanProduct` | new-request-field | supportedFeeRefundTypes |  |
| `updateLoanProductByExternalId` | new-request-field | enableChargeAmortization |  |
| `updateLoanProductByExternalId` | new-request-field | firstRepaymentDayOfMonth |  |
| `updateLoanProductByExternalId` | new-request-field | monthEndDueDateStrategy |  |
| `updateLoanProductByExternalId` | new-request-field | secondRepaymentDayOfMonth |  |
| `updateLoanProductByExternalId` | new-request-field | supportedFeeRefundTypes |  |
| `updateMap` | new-response-field | changes |  |
| `updateMap` | new-response-field | clientId |  |
| `updateMap` | new-response-field | commandId |  |
| `updateMap` | new-response-field | creditBureauReportData |  |
| `updateMap` | new-response-field | externalIdOrNull |  |
| `updateMap` | new-response-field | glimId |  |
| `updateMap` | new-response-field | groupId |  |
| `updateMap` | new-response-field | gsimId |  |
| `updateMap` | new-response-field | loanExternalId |  |
| `updateMap` | new-response-field | loanId |  |
| `updateMap` | new-response-field | officeId |  |
| `updateMap` | new-response-field | productId |  |
| `updateMap` | new-response-field | resourceExternalId |  |
| `updateMap` | new-response-field | resourceId |  |
| `updateMap` | new-response-field | resourceIdentifier |  |
| `updateMap` | new-response-field | rollbackTransaction |  |
| `updateMap` | new-response-field | savingsId |  |
| `updateMap` | new-response-field | subResourceExternalId |  |
| `updateMap` | new-response-field | subResourceId |  |
| `updateMap` | new-response-field | subResources |  |
| `updateMap` | new-response-field | transactionId |  |
| `updateMeetingAttendance` | new-request-field | meetingAttendance |  |
| `updateOffice` | new-request-field | parentId |  |
| `updateOfficeByExternalId` | new-request-field | parentId |  |
| `updatePermissions` | new-response-field | subResources |  |
| `updateProvisioningCategory` | new-response-field | subResources |  |
| `updateProvisioningCriteria` | new-request-field | definitions |  |
| `updateRate` | new-response-field | subResources |  |
| `updateRecurringDepositAccount` | new-request-field | clientId |  |
| `updateRecurringDepositAccount` | new-request-field | dateFormat |  |
| `updateRecurringDepositAccount` | new-request-field | depositPeriod |  |
| `updateRecurringDepositAccount` | new-request-field | depositPeriodFrequencyId |  |
| `updateRecurringDepositAccount` | new-request-field | expectedFirstDepositOnDate |  |
| `updateRecurringDepositAccount` | new-request-field | inMultiplesOfDepositTerm |  |
| `updateRecurringDepositAccount` | new-request-field | inMultiplesOfDepositTermTypeId |  |
| `updateRecurringDepositAccount` | new-request-field | interestCalculationDaysInYearType |  |
| `updateRecurringDepositAccount` | new-request-field | interestCalculationType |  |
| `updateRecurringDepositAccount` | new-request-field | interestCompoundingPeriodType |  |
| `updateRecurringDepositAccount` | new-request-field | interestPostingPeriodType |  |
| `updateRecurringDepositAccount` | new-request-field | isCalendarInherited |  |
| `updateRecurringDepositAccount` | new-request-field | isRateChartOverridden |  |
| `updateRecurringDepositAccount` | new-request-field | lockinPeriodFrequency |  |
| `updateRecurringDepositAccount` | new-request-field | lockinPeriodFrequencyType |  |
| `updateRecurringDepositAccount` | new-request-field | mandatoryRecommendedDepositAmount |  |
| `updateRecurringDepositAccount` | new-request-field | maxDepositTerm |  |
| `updateRecurringDepositAccount` | new-request-field | maxDepositTermTypeId |  |
| `updateRecurringDepositAccount` | new-request-field | minDepositTerm |  |
| `updateRecurringDepositAccount` | new-request-field | minDepositTermTypeId |  |
| `updateRecurringDepositAccount` | new-request-field | monthDayFormat |  |
| `updateRecurringDepositAccount` | new-request-field | nominalAnnualInterestRate |  |
| `updateRecurringDepositAccount` | new-request-field | preClosurePenalApplicable |  |
| `updateRecurringDepositAccount` | new-request-field | preClosurePenalInterest |  |
| `updateRecurringDepositAccount` | new-request-field | preClosurePenalInterestOnTypeId |  |
| `updateRecurringDepositAccount` | new-request-field | productId |  |
| `updateRecurringDepositAccount` | new-request-field | recurringFrequency |  |
| `updateRecurringDepositAccount` | new-request-field | recurringFrequencyType |  |
| `updateRecurringDepositAccount` | new-request-field | submittedOnDate |  |
| `updateRecurringDepositProduct` | new-request-field | closeDate |  |
| `updateRecurringDepositProduct` | new-request-field | dateFormat |  |
| `updateRecurringDepositProduct` | new-request-field | startDate |  |
| `updateSavingsAccount` | new-request-field | clientId |  |
| `updateSavingsAccount` | new-request-field | dateFormat |  |
| `updateSavingsAccount` | new-request-field | externalId |  |
| `updateSavingsAccount` | new-request-field | groupId |  |
| `updateSavingsAccount` | new-request-field | productId |  |
| `updateSavingsAccount` | new-request-field | submittedOnDate |  |
| `updateSavingsAccount` | new-request-field | withHoldTax |  |
| `updateSavingsAccount` | new-request-field | withdrawalFeeForTransfers |  |
| `updateSavingsAccountByExternalId` | new-request-field | clientId |  |
| `updateSavingsAccountByExternalId` | new-request-field | dateFormat |  |
| `updateSavingsAccountByExternalId` | new-request-field | externalId |  |
| `updateSavingsAccountByExternalId` | new-request-field | groupId |  |
| `updateSavingsAccountByExternalId` | new-request-field | productId |  |
| `updateSavingsAccountByExternalId` | new-request-field | submittedOnDate |  |
| `updateSavingsAccountByExternalId` | new-request-field | withHoldTax |  |
| `updateSavingsAccountByExternalId` | new-request-field | withdrawalFeeForTransfers |  |
| `updateSavingsProduct` | new-request-field | accountingRule |  |
| `updateSavingsProduct` | new-request-field | allowOverdraft |  |
| `updateSavingsProduct` | new-request-field | currencyCode |  |
| `updateSavingsProduct` | new-request-field | digitsAfterDecimal |  |
| `updateSavingsProduct` | new-request-field | enforceMinRequiredBalance |  |
| `updateSavingsProduct` | new-request-field | feesReceivableAccountId |  |
| `updateSavingsProduct` | new-request-field | inMultiplesOf |  |
| `updateSavingsProduct` | new-request-field | incomeFromFeeAccountId |  |
| `updateSavingsProduct` | new-request-field | incomeFromInterestId |  |
| `updateSavingsProduct` | new-request-field | incomeFromPenaltyAccountId |  |
| `updateSavingsProduct` | new-request-field | interestCalculationDaysInYearType |  |
| `updateSavingsProduct` | new-request-field | interestCalculationType |  |
| `updateSavingsProduct` | new-request-field | interestCompoundingPeriodType |  |
| `updateSavingsProduct` | new-request-field | interestOnSavingsAccountId |  |
| `updateSavingsProduct` | new-request-field | interestPayableAccountId |  |
| `updateSavingsProduct` | new-request-field | interestPostingPeriodType |  |
| `updateSavingsProduct` | new-request-field | interestReceivableAccountId |  |
| `updateSavingsProduct` | new-request-field | minRequiredOpeningBalance |  |
| `updateSavingsProduct` | new-request-field | name |  |
| `updateSavingsProduct` | new-request-field | nominalAnnualInterestRate |  |
| `updateSavingsProduct` | new-request-field | nominalAnnualInterestRateOverdraft |  |
| `updateSavingsProduct` | new-request-field | overdraftLimit |  |
| `updateSavingsProduct` | new-request-field | overdraftPortfolioControlId |  |
| `updateSavingsProduct` | new-request-field | penaltiesReceivableAccountId |  |
| `updateSavingsProduct` | new-request-field | savingsControlAccountId |  |
| `updateSavingsProduct` | new-request-field | savingsReferenceAccountId |  |
| `updateSavingsProduct` | new-request-field | shortName |  |
| `updateSavingsProduct` | new-request-field | transfersInSuspenseAccountId |  |
| `updateSavingsProduct` | new-request-field | withHoldTax |  |
| `updateSavingsProduct` | new-request-field | withdrawalFeeForTransfers |  |
| `updateSavingsProduct` | new-request-field | writeOffAccountId |  |
| `updateShareAccount` | new-request-field | charges |  |
| `updateShareDividend` | new-response-field | changes |  |
| `updateShareDividend` | new-response-field | clientId |  |
| `updateShareDividend` | new-response-field | commandId |  |
| `updateShareDividend` | new-response-field | creditBureauReportData |  |
| `updateShareDividend` | new-response-field | externalIdOrNull |  |
| `updateShareDividend` | new-response-field | glimId |  |
| `updateShareDividend` | new-response-field | groupId |  |
| `updateShareDividend` | new-response-field | gsimId |  |
| `updateShareDividend` | new-response-field | loanExternalId |  |
| `updateShareDividend` | new-response-field | loanId |  |
| `updateShareDividend` | new-response-field | officeId |  |
| `updateShareDividend` | new-response-field | productId |  |
| `updateShareDividend` | new-response-field | resourceExternalId |  |
| `updateShareDividend` | new-response-field | resourceId |  |
| `updateShareDividend` | new-response-field | resourceIdentifier |  |
| `updateShareDividend` | new-response-field | rollbackTransaction |  |
| `updateShareDividend` | new-response-field | savingsId |  |
| `updateShareDividend` | new-response-field | subResourceExternalId |  |
| `updateShareDividend` | new-response-field | subResourceId |  |
| `updateShareDividend` | new-response-field | subResources |  |
| `updateShareDividend` | new-response-field | transactionId |  |
| `updateShareProduct` | new-request-field | chargesSelected |  |
| `updateShareProduct` | new-request-field | paymentChannelToFundSourceMappings |  |
| `updateShareProduct` | new-request-field | sharesIssued |  |
| `updateShareProduct` | new-request-field | shortName |  |
| `updateShareProduct` | new-request-field | totalShares |  |
| `updateSms` | new-response-field | subResources |  |
| `updateSmsCampaign` | new-request-field | campaignName |  |
| `updateSmsCampaign` | new-request-field | campaignType |  |
| `updateSmsCampaign` | new-request-field | dateFormat |  |
| `updateSmsCampaign` | new-request-field | dateTimeFormat |  |
| `updateSmsCampaign` | new-request-field | isNotification |  |
| `updateSmsCampaign` | new-request-field | locale |  |
| `updateSmsCampaign` | new-request-field | message |  |
| `updateSmsCampaign` | new-request-field | paramValue |  |
| `updateSmsCampaign` | new-request-field | recurrence |  |
| `updateSmsCampaign` | new-request-field | recurrenceStartDate |  |
| `updateSmsCampaign` | new-request-field | runReportId |  |
| `updateSmsCampaign` | new-request-field | submittedOnDate |  |
| `updateSmsCampaign` | new-request-field | triggerType |  |
| `updateSmsCampaign` | new-response-field | subResources |  |
| `updateStaff` | new-request-field | dateFormat |  |
| `updateStaff` | new-request-field | locale |  |
| `updateStandingInstruction` | new-request-field | allowPartialTransfer |  |
| `updateTaxComponent` | new-request-field | creditAccountId |  |
| `updateTaxComponent` | new-request-field | creditAccountType |  |
| `updateTaxComponent` | new-request-field | debitAccountId |  |
| `updateTaxComponent` | new-request-field | debitAccountType |  |
| `updateUser` | new-request-field | username |  |
| `updateWorkingCapitalBreach` | new-response-field | subResources |  |
| `updateWorkingCapitalLoanProduct` | new-request-field | annualEir |  |
| `updateWorkingCapitalLoanProduct` | new-request-field | maxAnnualEir |  |
| `updateWorkingCapitalLoanProduct` | new-request-field | maxPaymentAmount |  |
| `updateWorkingCapitalLoanProduct` | new-request-field | minAnnualEir |  |
| `updateWorkingCapitalLoanProduct` | new-request-field | minPaymentAmount |  |
| `updateWorkingCapitalLoanProduct` | new-request-field | paymentAmount |  |
| `updateWorkingCapitalLoanProduct` | new-request-field | paymentAmountCalculationStrategy |  |
| `updateWorkingCapitalLoanProductByExternalId` | new-request-field | annualEir |  |
| `updateWorkingCapitalLoanProductByExternalId` | new-request-field | maxAnnualEir |  |
| `updateWorkingCapitalLoanProductByExternalId` | new-request-field | maxPaymentAmount |  |
| `updateWorkingCapitalLoanProductByExternalId` | new-request-field | minAnnualEir |  |
| `updateWorkingCapitalLoanProductByExternalId` | new-request-field | minPaymentAmount |  |
| `updateWorkingCapitalLoanProductByExternalId` | new-request-field | paymentAmount |  |
| `updateWorkingCapitalLoanProductByExternalId` | new-request-field | paymentAmountCalculationStrategy |  |
| `updateWorkingCapitalLoanRateByExternalId` | new-request-field | dateFormat |  |
| `updateWorkingCapitalLoanRateByExternalId` | new-response-field | subResources |  |
| `updateWorkingCapitalLoanRateById` | new-request-field | dateFormat |  |
| `updateWorkingCapitalLoanRateById` | new-response-field | subResources |  |
| `updateWorkingCapitalNearBreach` | new-response-field | subResources |  |
| `validate` | new-response-field | token |  |
| `validate` | new-response-field | validFrom |  |
| `validate` | new-response-field | validTo |  |

---

# FinCraft — Hand-written API ↔ Contract Drift

_Generated 2026-12-15T00:01:42.952Z_

Contract source: **image:apache/fineract:latest** · contract ops: **973** · hand-written routes: **916** (720 unique endpoints, 20 modules)

| Bucket | Count | Meaning |
|---|---:|---|
| ✅ Matched | 700 | endpoint (method+path) backed by a contract op |
| 🔴 Mismatch | 0 | same path, **wrong HTTP method** — a bug |
| 🟡 Unverified | 9 | hand-written path absent from the contract, unexplained |
| ⚫ External | 11 | absent from this contract, explicitly allowlisted (see reason) |
| ⚪ Uncovered | 274 | contract op no UI route reaches (backlog) |
| ⚙️ Dynamic | 3 | unresolved dynamic path (skipped) |

_19 of the Matched routes only matched via a wildcarded literal path segment (e.g. `/externalservice/SMS` against contract op `/externalservice/{servicename}`) — code-quality note, not a drift bug; see "Matched via literal segment" below._

_Note: Matched counts hand-written endpoints, not distinct contract ops, so Matched + Uncovered will exceed total contract ops by **6** — that's 19 hand-written routes collapsing onto only 13 distinct contract ops (e.g. 4 literal `externalservice/*` routes all hit the same parameterized op). Distinct contract ops actually covered = 973 − 274 = 699; the identity that always holds is Matched + External + Unverified = unique hand-written endpoints (720)._

## 🟡 Unverified (9)

- `GET /mixtaxonomy` (mix-xbrl.js:3)
- `GET /mixmapping` (mix-xbrl.js:4)
- `PUT /mixmapping` (mix-xbrl.js:5)
- `GET /mixreport` (mix-xbrl.js:6)
- `GET /cashiers` (organization.js:23)
- `GET /tellers/{}/transactions` (organization.js:39)
- `GET /tellers/{}/transactions/{}` (organization.js:40)
- `GET /tellers/{}/journals` (organization.js:41)
- `GET /cashiersjournal` (organization.js:47)

## ⚫ External (allowlisted) (11)

- `GET /self/userdetails` (misc.js:33) — Fineract Self-Service API — a separate API surface (customer/mobile self-service) that is not part of the back-office OpenAPI spec this contract is generated from. Verified 2026-08-02: zero '/self' paths anywhere in the real contract (965 ops).
- `POST /self/registration` (misc.js:34) — Fineract Self-Service API — a separate API surface (customer/mobile self-service) that is not part of the back-office OpenAPI spec this contract is generated from. Verified 2026-08-02: zero '/self' paths anywhere in the real contract (965 ops).
- `POST /self/registration/user` (misc.js:35) — Fineract Self-Service API — a separate API surface (customer/mobile self-service) that is not part of the back-office OpenAPI spec this contract is generated from. Verified 2026-08-02: zero '/self' paths anywhere in the real contract (965 ops).
- `POST /self/registration/resetpassword` (misc.js:36) — Fineract Self-Service API — a separate API surface (customer/mobile self-service) that is not part of the back-office OpenAPI spec this contract is generated from. Verified 2026-08-02: zero '/self' paths anywhere in the real contract (965 ops).
- `GET /self/beneficiaries/tpt` (misc.js:37) — Fineract Self-Service API — a separate API surface (customer/mobile self-service) that is not part of the back-office OpenAPI spec this contract is generated from. Verified 2026-08-02: zero '/self' paths anywhere in the real contract (965 ops).
- `POST /self/beneficiaries/tpt` (misc.js:38) — Fineract Self-Service API — a separate API surface (customer/mobile self-service) that is not part of the back-office OpenAPI spec this contract is generated from. Verified 2026-08-02: zero '/self' paths anywhere in the real contract (965 ops).
- `PUT /self/beneficiaries/tpt/{}` (misc.js:39) — Fineract Self-Service API — a separate API surface (customer/mobile self-service) that is not part of the back-office OpenAPI spec this contract is generated from. Verified 2026-08-02: zero '/self' paths anywhere in the real contract (965 ops).
- `DELETE /self/beneficiaries/tpt/{}` (misc.js:40) — Fineract Self-Service API — a separate API surface (customer/mobile self-service) that is not part of the back-office OpenAPI spec this contract is generated from. Verified 2026-08-02: zero '/self' paths anywhere in the real contract (965 ops).
- `GET /{}/downloadtemplate` (misc.js:155) — Generic entity-parameterized bulk-import helper (misc.js: makeBulkImportsAPI, called as template(entity)/upload(entity)). Per-entity coverage (which of the ~15+ importable resources are actually wired to a UI dropdown) is a call-site question in js/pages/** and js/ui/modal-dropdowns.js, not something this API-layer diff can see — tracked separately in OPEN-ITEMS.md section 4.
- `POST /{}/uploadtemplate` (misc.js:156) — Generic entity-parameterized bulk-import helper (misc.js: makeBulkImportsAPI, called as template(entity)/upload(entity)). Per-entity coverage (which of the ~15+ importable resources are actually wired to a UI dropdown) is a call-site question in js/pages/** and js/ui/modal-dropdowns.js, not something this API-layer diff can see — tracked separately in OPEN-ITEMS.md section 4.
- `DELETE /accounts/share/{}` (shares.js:8) — Fineract's contract has GET/POST/PUT (and a generic POST command handler) at /v1/accounts/{type}/{accountId} for share accounts, but no DELETE operation at all. shares.js:delete() targets a real endpoint with no contract-side support — likely returns 405/404 in practice; worth confirming against a live Fineract instance and possibly removing the UI action. Verified 2026-08-02 against the real contract.

## ⚪ Uncovered (274)

- activateLoan — `POST /internal/working-capital-loans/{}/activate`
- adjustLoanCharge — `POST /working-capital-loans/{}/charges/{}`
- adjustLoanChargeByChargeExternalId — `POST /working-capital-loans/{}/charges/external-id/{}`
- adjustLoanChargeByLoanAndChargeExternalId — `POST /working-capital-loans/external-id/{}/charges/external-id/{}`
- adjustLoanChargeByLoanExternalId — `POST /working-capital-loans/external-id/{}/charges/{}`
- adjustLoanTransactionByLoanAndTransactionExternalId — `POST /loans/external-id/{}/transactions/external-id/{}`
- adjustLoanTransactionByLoanExternalId — `POST /loans/external-id/{}/transactions/{}`
- adjustLoanTransactionByTransactionExternalId — `POST /loans/{}/transactions/external-id/{}`
- adjustSavingsAccountTransactionByExternalId — `POST /savingsaccounts/{}/transactions/external-id/{}`
- adjustSavingsAccountTransactionBySavingsAndTransactionExternalId — `POST /savingsaccounts/external-id/{}/transactions/external-id/{}`
- adjustSavingsAccountTransactionBySavingsExternalId — `POST /savingsaccounts/external-id/{}/transactions/{}`
- advancedQuerySavingsAccountTransactionsBySavingsExternalId — `POST /savingsaccounts/external-id/{}/transactions/query`
- attachOriginatorToLoanByExternalIds — `POST /loans/external-id/{}/originators/external-id/{}`
- attachOriginatorToLoanByLoanExternalId — `POST /loans/external-id/{}/originators/{}`
- attachOriginatorToLoanByOriginatorExternalId — `POST /loans/{}/originators/external-id/{}`
- attachOriginatorToWorkingCapitalLoan — `POST /working-capital-loans/{}/originators/{}`
- attachOriginatorToWorkingCapitalLoanByBothExternalIds — `POST /working-capital-loans/external-id/{}/originators/external-id/{}`
- attachOriginatorToWorkingCapitalLoanByLoanExternalId — `POST /working-capital-loans/external-id/{}/originators/{}`
- attachOriginatorToWorkingCapitalLoanByOriginatorExternalId — `POST /working-capital-loans/{}/originators/external-id/{}`
- authenticate — `POST /authentication`
- calculatePayoffSchedulePreview — `POST /payoff-schedule-preview`
- createBreachAction — `POST /working-capital-loans/{}/breach-actions`
- createBreachActionByExternalId — `POST /working-capital-loans/external-id/{}/breach-actions`
- createDelinquencyAction — `POST /working-capital-loans/{}/delinquency-actions`
- createDelinquencyActionByExternalId — `POST /working-capital-loans/external-id/{}/delinquency-actions`
- createDelinquencyActionLoanByExternalId — `POST /loans/external-id/{}/delinquency-actions`
- createLoanCharge — `POST /working-capital-loans/{}/charges`
- createLoanInterestPauseByExternalId — `POST /loans/external-id/{}/interest-pauses`
- createSavingsAccountTransactionBySavingsExternalId — `POST /savingsaccounts/external-id/{}/transactions`
- createWorkingCapitalBreach — `POST /working-capital/breach/breaches`
- createWorkingCapitalLoanNearBreachActionByExternalId — `POST /working-capital-loans/external-id/{}/near-breach-actions`
- createWorkingCapitalLoanNearBreachActionById — `POST /working-capital-loans/{}/near-breach-actions`
- createWorkingCapitalLoanProduct — `POST /working-capital-loan-products`
- createWorkingCapitalNearBreach — `POST /working-capital/near-breach`
- deleteAccountIdentifier — `DELETE /interoperation/parties/{}/{}`
- deleteAccountIdentifier_1 — `DELETE /interoperation/parties/{}/{}/{}`
- deleteAllExternalEvents — `DELETE /internal/externalevents`
- deleteByExternalId — `DELETE /loan-originators/external-id/{}`
- deleteClientByExternalId — `DELETE /clients/external-id/{}`
- deleteExternalAssetOwnerLoanProductAttribute — `DELETE /external-asset-owners/loan-product/{}/attributes/{}`
- deleteInternalProgressiveLoan — `DELETE /internal/loan/progressive/{}/model`
- deleteLastCobRun — `DELETE /internal/working-capital-loans/internal/lastCobRun`
- deleteLoanApplicationByExternalId — `DELETE /loans/external-id/{}`
- deleteLoanChargeByChargeExternalId — `DELETE /loans/{}/charges/external-id/{}`
- deleteLoanChargeByLoanAndChargeExternalId — `DELETE /loans/external-id/{}/charges/external-id/{}`
- deleteLoanChargeByLoanExternalId — `DELETE /loans/external-id/{}/charges/{}`
- deleteLoanInterestPauseByExternalId — `DELETE /loans/external-id/{}/interest-pauses/{}`
- deleteSavingsAccountByExternalId — `DELETE /savingsaccounts/external-id/{}`
- deleteWorkingCapitalBreach — `DELETE /working-capital/breach/breaches/{}`
- deleteWorkingCapitalLoanApplication — `DELETE /working-capital-loans/{}`
- deleteWorkingCapitalLoanApplicationByExternalId — `DELETE /working-capital-loans/external-id/{}`
- deleteWorkingCapitalLoanProduct — `DELETE /working-capital-loan-products/{}`
- deleteWorkingCapitalLoanProductByExternalId — `DELETE /working-capital-loan-products/external-id/{}`
- deleteWorkingCapitalNearBreach — `DELETE /working-capital/near-breach/{}`
- detachOriginatorFromLoanByExternalIds — `DELETE /loans/external-id/{}/originators/external-id/{}`
- detachOriginatorFromLoanByLoanExternalId — `DELETE /loans/external-id/{}/originators/{}`
- detachOriginatorFromLoanByOriginatorExternalId — `DELETE /loans/{}/originators/external-id/{}`
- detachOriginatorFromWorkingCapitalLoan — `DELETE /working-capital-loans/{}/originators/{}`
- detachOriginatorFromWorkingCapitalLoanByBothExternalIds — `DELETE /working-capital-loans/external-id/{}/originators/external-id/{}`
- detachOriginatorFromWorkingCapitalLoanByLoanExternalId — `DELETE /working-capital-loans/external-id/{}/originators/{}`
- detachOriginatorFromWorkingCapitalLoanByOriginatorExternalId — `DELETE /working-capital-loans/{}/originators/external-id/{}`
- executeLoanChargeByChargeExternalId — `POST /loans/{}/charges/external-id/{}`
- executeLoanChargeByLoanAndChargeExternalId — `POST /loans/external-id/{}/charges/external-id/{}`
- executeLoanChargeByLoanExternalId — `POST /loans/external-id/{}/charges`
- executeLoanChargeByLoanExternalIdOnExistingCharge — `POST /loans/external-id/{}/charges/{}`
- executeLoanCOBCatchUp_1 — `POST /working-capital-loans/catch-up`
- executeWorkingCapitalLoanChargeByLoanExternalId — `POST /working-capital-loans/external-id/{}/charges`
- executeWorkingCapitalLoanTransactionByExternalId — `POST /working-capital-loans/external-id/{}/transactions`
- executeWorkingCapitalLoanTransactionById — `POST /working-capital-loans/{}/transactions`
- executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionExternalId — `POST /working-capital-loans/external-id/{}/transactions/external-id/{}`
- executeWorkingCapitalLoanTransactionCommandByLoanExternalIdTransactionId — `POST /working-capital-loans/external-id/{}/transactions/{}`
- executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionExternalId — `POST /working-capital-loans/{}/transactions/external-id/{}`
- executeWorkingCapitalLoanTransactionCommandByLoanIdTransactionId — `POST /working-capital-loans/{}/transactions/{}`
- fetchCapitalizedIncomeDetailsByExternalId — `GET /loans/external-id/{}/capitalized-incomes`
- fetchLoanCapitalizedIncomeDataByExternalId — `GET /loans/external-id/{}/deferredincome`
- generateAmortizationSchedule — `POST /internal/working-capital-loans/{}/amortization-schedule`
- generateNextDelinquencyPeriod — `POST /internal/working-capital-loans/{}/generate-next-delinquency-period`
- getAccountByIdentifier — `GET /interoperation/parties/{}/{}`
- getAccountByIdentifier_1 — `GET /interoperation/parties/{}/{}/{}`
- getAdvancedPaymentAllocationRulesOfLoan — `GET /internal/loan/{}/advanced-payment-allocation-rules`
- getAllExternalEvents — `GET /internal/externalevents`
- getBulkTemplateCenter — `GET /centers/downloadtemplate`
- getBulkTemplateGroup — `GET /groups/downloadtemplate`
- getBulkTemplateStaff — `GET /staff/downloadtemplate`
- getBulkTemplateUser — `GET /users/downloadtemplate`
- getBuyDownFeesAllocationDataByExternalIds — `GET /loans/external-id/{}/buydown-fees/external-id/{}`
- getBuyDownFeesAllocationDataByLoanExternalId — `GET /loans/external-id/{}/buydown-fees/{}`
- getBuyDownFeesAllocationDataByTransactionExternalId — `GET /loans/{}/buydown-fees/external-id/{}`
- getCapitalizedIncomeAllocationDataByExternalIds — `GET /loans/external-id/{}/capitalized-incomes/external-id/{}`
- getCapitalizedIncomeAllocationDataByLoanExternalId — `GET /loans/external-id/{}/capitalized-incomes/{}`
- getCapitalizedIncomeAllocationDataByTransactionExternalId — `GET /loans/{}/capitalized-incomes/external-id/{}`
- getClientTemplate — `GET /clients/downloadtemplate`
- getCobPartitions — `GET /internal/cob/partitions/{}`
- getDelinquencyRangeScheduleTagHistoryByExternalId — `GET /working-capital-loans/external-id/{}/delinquencyrangetags`
- getDelinquencyRangeScheduleTagHistoryById — `GET /working-capital-loans/{}/delinquencyrangetags`
- getExternalGrammar — `GET /application.wadl/{}`
- getFixedDepositTemplate — `GET /fixeddepositaccounts/downloadtemplate`
- getFixedDepositTransactionTemplate — `GET /fixeddepositaccounts/transaction/downloadtemplate`
- getGlAccountsTemplate — `GET /glaccounts/downloadtemplate`
- getGuarantorTemplate — `GET /loans/{}/guarantors/downloadtemplate`
- getInternalClientAuditFields — `GET /internal/client/{}/audit`
- getJournalEntriesTemplate — `GET /journalentries/downloadtemplate`
- getLastCobRun — `POST /internal/working-capital-loans/internal/lastCobRun`
- getLoanAuditFields — `GET /internal/loan/{}/audit`
- getLoanRepaymentTemplate — `GET /loans/repayments/downloadtemplate`
- getLoansByStatus — `GET /internal/loan/status/{}`
- getLoansTemplate — `GET /loans/downloadtemplate`
- getLoanTransactionAuditFields — `GET /internal/loan/{}/transaction/{}/audit`
- getMaxTransactionDateOfActiveLoans — `GET /internal/loan/maxTransactionDateOfActiveLoan`
- getOfficeTemplate — `GET /offices/downloadtemplate`
- getOldestCOBProcessedLoan_1 — `GET /working-capital-loans/oldest-cob-closed`
- getRecurringDepositTemplate — `GET /recurringdepositaccounts/downloadtemplate`
- getRecurringDepositTransactionTemplate — `GET /recurringdepositaccounts/transactions/downloadtemplate`
- getSavingsAccountsByStatus — `GET /internal/savingsaccounts/status/{}`
- getSavingsTemplate — `GET /savingsaccounts/downloadtemplate`
- getSavingsTransactionTemplate — `GET /savingsaccounts/transactions/downloadtemplate`
- getShareAccountTemplate — `GET /accounts/{}/downloadtemplate`
- getWadl — `GET /application.wadl`
- getWorkingCapitalLoanNearBreachActionsByExternalId — `GET /working-capital-loans/external-id/{}/near-breach-actions`
- getWorkingCapitalLoanNearBreachActionsById — `GET /working-capital-loans/{}/near-breach-actions`
- getWorkingCapitalLoanRateChangeHistoryByExternalId — `GET /working-capital-loans/external-id/{}/rate-changes`
- getWorkingCapitalLoanRateChangeHistoryById — `GET /working-capital-loans/{}/rate-changes`
- getWorkingCapitalLoanTransactionTemplateByExternalId — `GET /working-capital-loans/external-id/{}/transactions/template`
- getWorkingCapitalLoanTransactionTemplateById — `GET /working-capital-loans/{}/transactions/template`
- handleCommandClientByExternalId — `POST /clients/external-id/{}`
- handleCommandsLoanByExternalId — `POST /loans/external-id/{}`
- handleCommandsLoanTransactionByLoanExternalId — `POST /loans/external-id/{}/transactions`
- handleCommandsSavingsAccountByExternalId — `POST /savingsaccounts/external-id/{}`
- isCatchUpRunning_1 — `GET /working-capital-loans/is-catch-up-running`
- loanReprocess — `POST /internal/cob/loan-reprocess/{}`
- markWorkingCapitalLoanAsFraudByExternalId — `PUT /working-capital-loans/external-id/{}/mark-as-fraud`
- markWorkingCapitalLoanAsFraudById — `PUT /working-capital-loans/{}/mark-as-fraud`
- modifyWorkingCapitalLoanApplicationByExternalId — `PUT /working-capital-loans/external-id/{}`
- modifyWorkingCapitalLoanApplicationById — `PUT /working-capital-loans/{}`
- placeLockOnLoanAccount — `POST /internal/loans/{}/place-lock/{}`
- placeLockOnWorkingCapitalLoanAccount — `POST /internal/working-capital-loans/{}/place-lock/{}`
- postBulkTemplateCenter — `POST /centers/uploadtemplate`
- postBulkTemplateGroup — `POST /groups/uploadtemplate`
- postBulkTemplateUser — `POST /users/uploadtemplate`
- postClientTemplate — `POST /clients/uploadtemplate`
- postFixedDepositTemplate — `POST /fixeddepositaccounts/uploadtemplate`
- postFixedDepositTransactionTemplate — `POST /fixeddepositaccounts/transaction/uploadtemplate`
- postGlAccountsTemplate — `POST /glaccounts/uploadtemplate`
- postGuarantorTemplate — `POST /loans/{}/guarantors/uploadtemplate`
- postJournalEntriesTemplate — `POST /journalentries/uploadtemplate`
- postLoanRepaymentTemplate — `POST /loans/repayments/uploadtemplate`
- postLoanTemplate — `POST /loans/uploadtemplate`
- postOfficeTemplate — `POST /offices/uploadtemplate`
- postRecurringDepositTemplate — `POST /recurringdepositaccounts/uploadtemplate`
- postRecurringDepositTransactionsTemplate — `POST /recurringdepositaccounts/transactions/uploadtemplate`
- postSavingsTemplate — `POST /savingsaccounts/uploadtemplate`
- postSavingsTransactionTemplate — `POST /savingsaccounts/transactions/uploadtemplate`
- postShareAccountTemplate — `POST /accounts/{}/uploadtemplate`
- postTemplate — `POST /staff/uploadtemplate`
- previewReAgeLoanScheduleByLoanExternalId — `GET /loans/external-id/{}/transactions/reage-preview`
- previewReAmortizeLoanScheduleByLoanExternalId — `GET /loans/external-id/{}/transactions/reamortization-preview`
- registerAccountIdentifier — `POST /interoperation/parties/{}/{}`
- registerAccountIdentifier_1 — `POST /interoperation/parties/{}/{}/{}`
- retrieveAllClientAccountsByExternalId — `GET /clients/external-id/{}/accounts`
- retrieveAllClientTransactionsByClientExternalId — `GET /clients/external-id/{}/transactions`
- retrieveAllLoanChargesByLoanExternalId — `GET /loans/external-id/{}/charges`
- retrieveAllLoanInterestPausesByExternalId — `GET /loans/external-id/{}/interest-pauses`
- retrieveAllLoanTransactionsByExternalId — `GET /loans/external-id/{}/transactions`
- retrieveAllWorkingCapitalBreaches — `GET /working-capital/breach/breaches`
- retrieveAllWorkingCapitalLoanChargesByLoanExternalId — `GET /working-capital-loans/external-id/{}/charges`
- retrieveAllWorkingCapitalLoanChargesByLoanId — `GET /working-capital-loans/{}/charges`
- retrieveAllWorkingCapitalLoanProducts — `GET /working-capital-loan-products`
- retrieveAllWorkingCapitalLoans — `GET /working-capital-loans`
- retrieveAllWorkingCapitalNearBreaches — `GET /working-capital/near-breach`
- retrieveAmortizationSchedule — `GET /working-capital-loans/{}/amortization-schedule`
- retrieveApprovalTemplateByExternalId — `GET /loans/external-id/{}/template`
- retrieveApprovedAmountHistoryLoanByExternalId — `GET /loans/external-id/{}/approved-amount`
- retrieveBreachActions — `GET /working-capital-loans/{}/breach-actions`
- retrieveBreachActionsByExternalId — `GET /working-capital-loans/external-id/{}/breach-actions`
- retrieveBreachSchedule — `GET /working-capital-loans/{}/breach-schedule`
- retrieveByExternalId — `GET /loan-originators/external-id/{}`
- retrieveClientObligeeDetailsByExternalId — `GET /clients/external-id/{}/obligeedetails`
- retrieveClientTransactionByClientAndTransactionExternalId — `GET /clients/external-id/{}/transactions/external-id/{}`
- retrieveClientTransactionByClientExternalId — `GET /clients/external-id/{}/transactions/{}`
- retrieveClientTransactionByTransactionExternalId — `GET /clients/{}/transactions/external-id/{}`
- retrieveClientTransferTemplateByExternalId — `GET /clients/external-id/{}/transferproposaldate`
- retrieveDelinquencyActions — `GET /working-capital-loans/{}/delinquency-actions`
- retrieveDelinquencyActionsByExternalId — `GET /working-capital-loans/external-id/{}/delinquency-actions`
- retrieveDelinquencyActionsLoanByExternalId — `GET /loans/external-id/{}/delinquency-actions`
- retrieveDelinquencyRangeSchedule — `GET /working-capital-loans/{}/delinquency-range-schedule`
- retrieveDelinquencyTagHistoryLoanByExternalId — `GET /loans/external-id/{}/delinquencytags`
- retrieveExternalAssetOwnerLoanAttributes — `GET /external-asset-owners/loans/{}/attributes`
- retrieveExternalAssetOwnerLoanAttributesByLoanExternalId — `GET /external-asset-owners/loans/external-id/{}/attributes`
- retrieveLoanBuyDownFeeAmortizationDetailsByExternalId — `GET /loans/external-id/{}/buydown-fees`
- retrieveLoanPointInTimeByExternalId — `GET /loans/at-date/external-id/{}`
- retrieveLoanProductDetailsByExternalId — `GET /loanproducts/external-id/{}`
- retrieveLoansPointInTimeByExternalIds — `POST /loans/at-date/search/external-id`
- retrieveOneClientByExternalId — `GET /clients/external-id/{}`
- retrieveOneInternalProgressiveLoan — `GET /internal/loan/progressive/{}/model`
- retrieveOneLoanByExternalId — `GET /loans/external-id/{}`
- retrieveOneLoanChargeByChargeExternalId — `GET /loans/{}/charges/external-id/{}`
- retrieveOneLoanChargeByLoanAndChargeExternalId — `GET /loans/external-id/{}/charges/external-id/{}`
- retrieveOneLoanChargeByLoanExternalId — `GET /loans/external-id/{}/charges/{}`
- retrieveOneLoanTransactionByExternalId — `GET /loans/{}/transactions/external-id/{}`
- retrieveOneLoanTransactionByLoanExternalId — `GET /loans/external-id/{}/transactions/{}`
- retrieveOneLoanTransactionByLoanExternalIdAndTransactionExternalId — `GET /loans/external-id/{}/transactions/external-id/{}`
- retrieveOneOfficeByExternalId — `GET /offices/external-id/{}`
- retrieveOneSavingsAccountTransactionByExternalId — `GET /savingsaccounts/{}/transactions/external-id/{}`
- retrieveOneSavingsAccountTransactionBySavingsAndTransactionExternalId — `GET /savingsaccounts/external-id/{}/transactions/external-id/{}`
- retrieveOneSavingsAccountTransactionBySavingsExternalId — `GET /savingsaccounts/external-id/{}/transactions/{}`
- retrieveOneWorkingCapitalLoanProduct — `GET /working-capital-loan-products/{}`
- retrieveOneWorkingCapitalLoanProductByExternalId — `GET /working-capital-loan-products/external-id/{}`
- retrieveOriginatorsByLoanExternalId — `GET /loans/external-id/{}/originators`
- retrieveOriginatorsByWorkingCapitalLoanExternalId — `GET /working-capital-loans/external-id/{}/originators`
- retrieveOriginatorsByWorkingCapitalLoanId — `GET /working-capital-loans/{}/originators`
- retrieveSavingsAccountByExternalId — `GET /savingsaccounts/external-id/{}`
- retrieveTemplateExternalAssetOwnerLoanProductAttributes — `GET /external-asset-owners/loan-product/template`
- retrieveTemplateLoanChargeByLoanExternalId — `GET /loans/external-id/{}/charges/template`
- retrieveTemplateLoanTransactionByLoanExternalId — `GET /loans/external-id/{}/transactions/template`
- retrieveTemplateSavingsAccountTransactionBySavingsExternalId — `GET /savingsaccounts/external-id/{}/transactions/template`
- retrieveTemplateWorkingCapitalLoanCharge — `GET /working-capital-loans/{}/charges/template`
- retrieveTemplateWorkingCapitalLoanChargeByLoanExternalId — `GET /working-capital-loans/external-id/{}/charges/template`
- retrieveTemplateWorkingCapitalLoanProduct — `GET /working-capital-loan-products/template`
- retrieveWorkingCapitalBreach — `GET /working-capital/breach/breaches/{}`
- retrieveWorkingCapitalBreachTemplate — `GET /working-capital/breach/template`
- retrieveWorkingCapitalLoanActionTemplate — `GET /working-capital-loans/{}/template`
- retrieveWorkingCapitalLoanByExternalId — `GET /working-capital-loans/external-id/{}`
- retrieveWorkingCapitalLoanById — `GET /working-capital-loans/{}`
- retrieveWorkingCapitalLoanCharge — `GET /working-capital-loans/{}/charges/{}`
- retrieveWorkingCapitalLoanChargeByChargeExternalId — `GET /working-capital-loans/{}/charges/external-id/{}`
- retrieveWorkingCapitalLoanChargeByLoanAndChargeExternalId — `GET /working-capital-loans/external-id/{}/charges/external-id/{}`
- retrieveWorkingCapitalLoanChargeByLoanExternalId — `GET /working-capital-loans/external-id/{}/charges/{}`
- retrieveWorkingCapitalLoanTemplate — `GET /working-capital-loans/template`
- retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndExternalTransactionId — `GET /working-capital-loans/external-id/{}/transactions/external-id/{}`
- retrieveWorkingCapitalLoanTransactionByExternalLoanIdAndTransactionId — `GET /working-capital-loans/external-id/{}/transactions/{}`
- retrieveWorkingCapitalLoanTransactionByExternalTransactionId — `GET /working-capital-loans/{}/transactions/external-id/{}`
- retrieveWorkingCapitalLoanTransactionById — `GET /working-capital-loans/{}/transactions/{}`
- retrieveWorkingCapitalLoanTransactionsByExternalId — `GET /working-capital-loans/external-id/{}/transactions`
- retrieveWorkingCapitalLoanTransactionsById — `GET /working-capital-loans/{}/transactions`
- retrieveWorkingCapitalNearBreach — `GET /working-capital/near-breach/{}`
- searchClientsByText — `POST /clients/search`
- searchSavingsAccountTransactionsBySavingsExternalId — `GET /savingsaccounts/external-id/{}/transactions/search`
- stateTransitionWorkingCapitalLoanByExternalId — `POST /working-capital-loans/external-id/{}`
- stateTransitionWorkingCapitalLoanById — `POST /working-capital-loans/{}`
- submitWorkingCapitalLoanApplication — `POST /working-capital-loans`
- transferRequestWithIdByExternalId — `POST /external-asset-owners/transfers/external-id/{}`
- transferRequestWithLoanExternalId — `POST /external-asset-owners/transfers/loans/external-id/{}`
- undoClientTransactionByClientAndTransactionExternalId — `POST /clients/external-id/{}/transactions/external-id/{}`
- undoClientTransactionByClientExternalId — `POST /clients/external-id/{}/transactions/{}`
- undoClientTransactionByTransactionExternalId — `POST /clients/{}/transactions/external-id/{}`
- undoWaiveChargeLoanTransactionByLoanAndTransactionExternalId — `PUT /loans/external-id/{}/transactions/external-id/{}`
- undoWaiveChargeLoanTransactionByLoanExternalId — `PUT /loans/external-id/{}/transactions/{}`
- undoWaiveChargeLoanTransactionByTransactionExternalId — `PUT /loans/{}/transactions/external-id/{}`
- updateApprovedAmountLoanByExternalId — `PUT /loans/external-id/{}/approved-amount`
- updateAvailableDisbursementAmountLoanByExternalId — `PUT /loans/external-id/{}/available-disbursement-amount`
- updateByExternalId — `PUT /loan-originators/external-id/{}`
- updateClientByExternalId — `PUT /clients/external-id/{}`
- updateExternalAssetOwnerLoanAttribute — `PUT /external-asset-owners/loans/{}/attributes`
- updateInternalGlobalConfiguration — `PUT /internal/configurations/name/{}/value/{}`
- updateInternalProgressiveLoan — `POST /internal/loan/progressive/{}/model`
- updateLoanApplicationByExternalId — `PUT /loans/external-id/{}`
- updateLoanChargeByChargeExternalId — `PUT /loans/{}/charges/external-id/{}`
- updateLoanChargeByLoanAndChargeExternalId — `PUT /loans/external-id/{}/charges/external-id/{}`
- updateLoanChargeByLoanExternalId — `PUT /loans/external-id/{}/charges/{}`
- updateLoanCobLastDate — `POST /internal/cob/fast-forward-cob-date-of-loan/{}`
- updateLoanInterestPauseByExternalId — `PUT /loans/external-id/{}/interest-pauses/{}`
- updateLoanProductByExternalId — `PUT /loanproducts/external-id/{}`
- updateLoanStatus — `PUT /internal/loan/{}/status/{}`
- updateOfficeByExternalId — `PUT /offices/external-id/{}`
- updateSavingsAccountByExternalId — `PUT /savingsaccounts/external-id/{}`
- updateSavingsAccountStatus — `PUT /internal/savingsaccounts/{}/status/{}`
- updateWorkingCapitalBreach — `PUT /working-capital/breach/breaches/{}`
- updateWorkingCapitalLoanDiscountByExternalId — `PUT /working-capital-loans/external-id/{}/discount`
- updateWorkingCapitalLoanDiscountById — `PUT /working-capital-loans/{}/discount`
- updateWorkingCapitalLoanProduct — `PUT /working-capital-loan-products/{}`
- updateWorkingCapitalLoanProductByExternalId — `PUT /working-capital-loan-products/external-id/{}`
- updateWorkingCapitalLoanRateByExternalId — `PUT /working-capital-loans/external-id/{}/payment-rate`
- updateWorkingCapitalLoanRateById — `PUT /working-capital-loans/{}/payment-rate`
- updateWorkingCapitalNearBreach — `PUT /working-capital/near-breach/{}`

## ⚙️ Dynamic (3)

- `GET /interoperation/parties/${encodeURIComponent(idType)}/${encodeURIComponent(idValue)}${subIdOrType ? `/${encodeURIComponent(subIdOrType)}` : ''}` (interoperation.js:11)
- `POST /interoperation/parties/${encodeURIComponent(idType)}/${encodeURIComponent(idValue)}${subIdOrType ? `/${encodeURIComponent(subIdOrType)}` : ''}` (interoperation.js:13)
- `DELETE /interoperation/parties/${encodeURIComponent(idType)}/${encodeURIComponent(idValue)}${subIdOrType ? `/${encodeURIComponent(subIdOrType)}` : ''}` (interoperation.js:15)

## 🔎 Matched via literal segment (code-quality note) (19)

- `GET /externalservice/SMS` (integrations.js:21) → retrieveExternalServicesConfiguration
- `PUT /externalservice/SMS` (integrations.js:21) → updateExternalServicesConfiguration
- `GET /externalservice/SMTP` (integrations.js:22) → retrieveExternalServicesConfiguration
- `PUT /externalservice/SMTP` (integrations.js:22) → updateExternalServicesConfiguration
- `GET /externalservice/S3` (integrations.js:24) → retrieveExternalServicesConfiguration
- `PUT /externalservice/S3` (integrations.js:24) → updateExternalServicesConfiguration
- `GET /externalservice/NOTIFICATION` (integrations.js:25) → retrieveExternalServicesConfiguration
- `PUT /externalservice/NOTIFICATION` (integrations.js:25) → updateExternalServicesConfiguration
- `GET /products/share` (products.js:25) → retrieveAllShareProducts
- `GET /products/share/{}` (products.js:26) → retrieveOneShareProduct
- `GET /products/share/template` (products.js:27) → retrieveTemplateShareProduct
- `POST /products/share` (products.js:28) → createShareProduct
- `PUT /products/share/{}` (products.js:29) → updateShareProduct
- `GET /accounts/share` (shares.js:3) → retrieveAllShareAccounts
- `GET /accounts/share/{}` (shares.js:4) → retrieveOneShareAccount
- `GET /accounts/share/template` (shares.js:5) → retrieveTemplateShareAccount
- `POST /accounts/share` (shares.js:6) → createShareAccount
- `PUT /accounts/share/{}` (shares.js:7) → updateShareAccount
- `POST /accounts/share/{}` (shares.js:10) → handleCommandsShareAccount
