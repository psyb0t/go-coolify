# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.14.4, 2027-01-01

- Update the doc comments of `UpdateDatabaseByUuidJSONBody.PublicPort` and `PublicPortTimeout`: changing them on a public database restarts the proxy, so the token needs the deploy permission.
- Add the same doc comments to `PatchServiceDatabaseByServiceAndDatabaseUuidJSONBody.PublicPort` and `PublicPortTimeout`.
- Update the doc comments of `UpdateServerImageScanning` and `MigrateServerBetweenInstances` and their `WithBody` and `WithResponse` variants. Turning on image scanning needs a token with write and deploy. The migration needs read:sensitive, write and deploy.
- Update the `MigrateServerBetweenInstancesJSONBody.TargetToken` comment: the target token needs root, or write and deploy.
- No exported API changes.

## v0.14.3, 2026-12-30

- Add `CreateDatabase` (`*bool`) and `PostgresDatabase` (`*string`) to `DatabaseImportRequest0`, `DatabaseImportRequest1` and `DatabaseImportRequest2`. They send `create_database` and `postgres_database` in the import request.
- `PostgresDatabase` names the database to restore a single-database PostgreSQL backup into. It defaults to `POSTGRES_DB` of the container, and the import fails when that database does not exist. Set `CreateDatabase` to true to create it first. `CreateDatabase` needs `PostgresDatabase`.
- No fields or functions were removed or changed.

## v0.14.2, 2026-12-29

- Add `Client.RestoreServerPreviousIpByUuid` and `ClientWithResponses.RestoreServerPreviousIpByUuidWithResponse` for `POST /servers/{uuid}/previous-ip/restore`. The call puts back the IP address that Coolify replaced with a placeholder after the server stayed unreachable, then starts a validation. It fails when the IP is not a placeholder, when there is no previous IP, or when another server uses the previous IP and SSH port.
- Add `RestoreServerPreviousIpByUuidResponse`, `NewRestoreServerPreviousIpByUuidRequest` and `ParseRestoreServerPreviousIpByUuidResponse`. The response has typed `JSON200`, `JSON400`, `JSON401`, `JSON404` and `JSON422` fields.
- Add `RestoreServerPreviousIpByUuid` to `ClientInterface` and `RestoreServerPreviousIpByUuidWithResponse` to `ClientWithResponsesInterface`. Custom implementations of these interfaces, such as mocks, need the new methods.

## v0.14.1, 2026-12-18

- Add optional `Since` and `Until` fields (`*string`) to the log query parameter types `GetApplicationLogsByUuidParams`, `GetPreviewApplicationLogsByPullRequestIdParams`, `GetDatabaseLogsByUuidParams`, `GetServiceLogsByUuidParams`, `GetServiceApplicationLogsByServiceAndAppUuidParams`, `PostServiceApplicationLogsByServiceAndAppUuidParams`, `GetServiceDatabaseLogsByServiceAndDatabaseUuidParams`.
- `Since` accepts an RFC 3339 timestamp, a Unix timestamp or a duration before now such as `2h`. `Until` takes the same formats, and `Lines` then counts back from that time.
- The matching `New...Request` builders send `since` and `until` as query parameters when set.
- No fields or functions were removed or changed.

## v0.14.0, 2026-12-15

- Breaking: remove `Client.UploadDatabaseImport`, `Client.UploadServiceDatabaseImport`, `ClientWithResponses.UploadDatabaseImportWithResponse`, `ClientWithResponses.UploadServiceDatabaseImportWithResponse`, `NewUploadDatabaseImportRequest` and `NewUploadServiceDatabaseImportRequest`. The upload is now multipart. Migration: call `UploadDatabaseImportWithBody`, `UploadServiceDatabaseImportWithBody`, `UploadDatabaseImportWithBodyWithResponse` or `UploadServiceDatabaseImportWithBodyWithResponse`, or use `NewUploadDatabaseImportRequestWithBody` and `NewUploadServiceDatabaseImportRequestWithBody`.
- Add `DatabaseImportUpload`, `UploadDatabaseImportMultipartRequestBody` and `UploadServiceDatabaseImportMultipartRequestBody` for chunked backup file uploads.
- Add `ListApplicationStorageBackupExecutions`, `ListDatabaseStorageBackupExecutions` and `ListServiceStorageBackupExecutions`, with `WithResponse` variants, `Params`, `Response` types, `New...Request` builders and `Parse...Response` functions.
- Add `VolumeBackupExecutionList` and `VolumeBackupExecutionListExecutionsStatus` with the constants `Failed`, `Running` and `Success` suffixes.
- Add typed `JSON200` and `GetJSON200` to `RunApplicationStorageBackupResponse`, `RunDatabaseStorageBackupResponse` and `RunServiceStorageBackupResponse`.
- `ClientInterface` and `ClientWithResponsesInterface` gain and lose the methods above. Custom implementations, such as mocks, need updating.
- Update the `User.ForcePasswordReset` and `User.TwoFactorConfirmedAt` comments: only team admins and owners receive them.

## v0.13.4, 2026-12-11

- Require Go 1.26.12 in `go.mod`, up from 1.26.11. Go 1.26.12 fixes three standard library vulnerabilities, including GO-2026-7049 in `net/http`.
- Move `Dockerfile.dev` to the `golang:1.26.12-trixie` image, pinned by digest.
- Update the minimum Go version in the `go-coolify` skill setup reference.
- No exported API changes.

## v0.13.3, 2026-12-06

- Add `Client.GetCurrentTeamMembersDeprecated` and `ClientWithResponses.GetCurrentTeamMembersDeprecatedWithResponse` for `GET /teams/current/members`, a deprecated alias of `GET /team/members`.
- Add `GetCurrentTeamMembersDeprecatedResponse`, `NewGetCurrentTeamMembersDeprecatedRequest` and `ParseGetCurrentTeamMembersDeprecatedResponse`. The response has typed `JSON200` (`*[]User`), `JSON400` and `JSON401` fields.
- Add `GetCurrentTeamMembersDeprecated` to `ClientInterface` and `GetCurrentTeamMembersDeprecatedWithResponse` to `ClientWithResponsesInterface`. Custom implementations of these interfaces, such as mocks, need the new methods.

## v0.13.2, 2026-12-03

- Add `PrivateKey.IsWeak`, which is true for RSA keys with fewer than 3072 bits and for DSA keys.
- Add `PrivateKey.KeyBits`, the key size in bits. It is nil when the key cannot be loaded.
- Add `PrivateKey.KeyType` of the new type `PrivateKeyKeyType`, with the constants `PrivateKeyKeyTypeDsa`, `PrivateKeyKeyTypeEcdsa`, `PrivateKeyKeyTypeEd25519` and `PrivateKeyKeyTypeRsa`, and a `Valid` method.

## v0.13.1, 2026-11-28

- `ParseRestartApplicationByUuidResponse` and `ParseStartApplicationByUuidResponse` now handle a 429 status code from the updated spec. A 429 response without a content type parses without error and leaves the typed `JSON` fields nil.

## v0.13.0, 2026-11-20

- Breaking: `ListResources200JSONResponseBody_Item.AdditionalProperties` changes from `map[string]interface{}` to `map[string]json.RawMessage`. Migration: unmarshal the raw values yourself.
- Breaking: `ListResources200JSONResponseBody_Item.Get` now returns `json.RawMessage` instead of `interface{}`, and `ListResources200JSONResponseBody_Item.Set` takes a `json.RawMessage` value.
- `scripts/patch-spec.sh` now maps every `additionalProperties: true` in the spec to `json.RawMessage`. This clears the semgrep finding (CWE-502) on the generated unmarshaller. The wire format does not change.

## v0.12.1, 2026-11-18

- Add `ServerSetting.PublicIpv4` and `ServerSetting.PublicIpv6`, the public addresses that DNS records of resources on a server point to. Null uses the server IP.
- Add `PublicIpv4` and `PublicIpv6` to `UpdateServerByUuidJSONBody` and `UpdateServerByUuidJSONRequestBody`. They set the addresses used for DNS checks and records on servers that Coolify reaches over a private network. Null removes them.
- Update the doc comments of `DeleteBackupConfigurationByUuid` and `DeleteBackupExecutionByUuid`: when the server is not reachable, the local backup files stay on the server.
- Update the doc comment of `StartServiceByUuid`: it pulls the latest images first.

## v0.12.0, 2026-11-15

- Breaking: `ListDeploymentsByAppUuidResponse.JSON200` and `GetJSON200` change from `*[]Application` to a pointer to an anonymous struct with `Count` and `Deployments` (`*[]ApplicationDeploymentQueue`). Migration: read `Deployments` for the list and `Count` for the total.
- Add `ListDeploymentsByAppUuidResponse.JSON404` and `GetJSON404`, which the parser fills for HTTP 404 responses.
- Add `DeleteBackups` to `DeleteApplicationByUuidParams`, `DeleteDatabaseByUuidParams` and `DeleteServiceByUuidParams`.
- Add `RemoveResourcesFromServer` to `DeleteServerByUuidParams`. Set it to false to delete resources from Coolify and leave them running on the server.
- Fix the `ApplicationDeploymentQueue` doc comment, which said "Project model".
- Move the development image and `go.mod` to Go 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 that `make sec` reported on 1.26.10.

## v0.11.0, 2026-11-10

- Breaking: `UpdateServerImageScanningJSONBody.IsImageScanEnabled` and the field on `UpdateServerImageScanningJSONRequestBody` change from `bool` to `*bool`. Migration: assign a pointer, for example `&enabled`.
- Breaking: the anonymous 200 structs of `GetServerImageScanningResponse` and `ListVulnerabilitiesResponse` (`JSON200` and `GetJSON200`) change, so they are different types. Code that names these types must change.
- Breaking: `ResourceVulnerabilitiesOffReasonInstance` is removed.
- Add `ImageScanCpus`, `ImageScanGrypeTimeout`, `ImageScanMemoryMb` and `ImageScanSyftTimeout` to `UpdateServerImageScanningJSONBody`, `UpdateServerImageScanningJSONRequestBody` and the `GetServerImageScanningResponse` 200 body, with typed enums such as `UpdateServerImageScanningJSONBodyImageScanCpus` and `GetServerImageScanning200JSONResponseBodyImageScanMemoryMb`, each with a `Valid` method.
- Add `ServerSetting.IsSshHostKeyCheckEnforced`.

## v0.10.0, 2026-11-07

- Breaking: `CreateS3StorageJSONBody.Bucket`, `Region` and `Secret` change from `string` to `*string`, and the same fields change on `CreateS3StorageJSONRequestBody`. Migration: assign a pointer, for example `&bucket`.
- Breaking: `UpdateTokenTeamJSONBody.IsBuildServerFallbackEnabled` and the field on `UpdateTokenTeamJSONRequestBody` change from `bool` to `*bool`. Migration: assign a pointer.
- Breaking: the anonymous 200 structs of `ListS3StoragesResponse` and `GetS3StorageByUuidResponse` (`JSON200` and `GetJSON200`) gain `PrivateKeyUuid`, `SftpHostKey` and `Type`, so they are different types. Code that names these types must change.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gain methods, so custom implementations or mocks must add `ListVulnerabilities`, `GetApplicationVulnerabilities`, `GetDatabaseVulnerabilities`, `GetServiceVulnerabilities`, `GetServerImageScanning`, `UpdateServerImageScanning`, `ResetServerHostKeyByUuid`, `ResetServerHostKeyByUuidWithBody` and the matching `WithResponse` methods.
- Add vulnerability calls on `Client` and `ClientWithResponses`: `ListVulnerabilities`, `GetApplicationVulnerabilities`, `GetDatabaseVulnerabilities` and `GetServiceVulnerabilities`, with their params and response types, `ResourceVulnerabilities`, `SecurityStatus` and the `Vulnerability...` query types.
- Add image scanning calls: `GetServerImageScanning`, `UpdateServerImageScanning` and `UpdateServerImageScanningWithBody`, with the `New...Request` and `Parse...Response` functions.
- Add `ResetServerHostKeyByUuid` and `ResetServerHostKeyByUuidWithBody`, with `ResetServerHostKeyByUuidJSONBody`.
- Add `IsImageScanEnabled` to the application create bodies and to `UpdateApplicationByUuidJSONBody`, and `ScanImagesOnNewServers` to `Team` and `UpdateTokenTeamJSONBody`.
- Add `Type` and `PrivateKeyUuid` to `CreateS3StorageJSONBody`, with `CreateS3StorageJSONBodyType` values `S3`, `Sftp`, `Ftps` and `Webdav`. Add `PrivateKeyUuid` to `UpdateS3StorageByUuidJSONBody`.
- Add SSH host key fields to `ServerSetting`, including `SshHostKey`, `SshHostKeySource` and `IsSshHostKeyCheckDisabled`. Add `CreateServerJSONBody.SshHostKey`, `DeleteServerByUuidParams.RemoveSshKey` and `Application.GitSshKnownHosts`.

## v0.9.0, 2026-11-05

- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gain methods, so custom implementations or mocks of these interfaces must add `CreatePrivateGiteaAppApplication`, `CreatePrivateGiteaAppApplicationWithBody`, `ListGiteaApps` and the matching `WithResponse` methods.
- Add Gitea app calls on `Client` and `ClientWithResponses`: `ListGiteaApps`, `CreatePrivateGiteaAppApplication` and `CreatePrivateGiteaAppApplicationWithBody`, with the `WithResponse` variants, the `ListGiteaAppsResponse` and `CreatePrivateGiteaAppApplicationResponse` types, and the `New...Request` and `Parse...Response` functions.
- Add `CreatePrivateGiteaAppApplicationJSONBody` and `CreatePrivateGiteaAppApplicationJSONRequestBody`, with enum types for build pack, redirect, static image and HTTP basic auth hash algorithm.
- Add `IncludeNetworkHostsInBuild` to `ApplicationSetting`, to the application create bodies (`CreateDockerfileApplicationJSONBody`, `CreateDockerimageApplicationJSONBody`, `CreatePrivateDeployKeyApplicationJSONBody`, `CreatePrivateGithubAppApplicationJSONBody`, `CreatePublicApplicationJSONBody`), to `UpdateApplicationByUuidJSONBody` and to the matching `JSONRequestBody` types.
- Add `GiteaAppUuid` to `UpdateApplicationByUuidJSONBody` and `UpdateApplicationByUuidJSONRequestBody`.

## v0.8.0, 2026-11-03

- Breaking: the anonymous response structs for S3 storages gain a `SkipTlsVerification` field. This changes the types of `ListS3StoragesResponse.JSON200`, `ListS3StoragesResponse.GetJSON200`, `GetS3StorageByUuidResponse.JSON200` and `GetS3StorageByUuidResponse.GetJSON200`. Code that assigns these values to a hand-written identical struct type must add the field.
- Add `SkipTlsVerification` to `CreateS3StorageJSONBody`, `UpdateS3StorageByUuidJSONBody` and their `JSONRequestBody` types.
- Add `IsAutoCancelBuildingDeploymentsEnabled` and `IsAutoCancelQueuedDeploymentsEnabled` to the application create bodies (`CreateDockerfileApplicationJSONBody`, `CreateDockerimageApplicationJSONBody`, `CreatePrivateDeployKeyApplicationJSONBody`, `CreatePrivateGithubAppApplicationJSONBody`, `CreatePublicApplicationJSONBody`), to `UpdateApplicationByUuidJSONBody` and to the matching `JSONRequestBody` types.
- Add the `CancelPrevious` parameter to `DeployByTagOrUuidParams`, with the `DeployByTagOrUuidParamsCancelPrevious` type and the values `DeployByTagOrUuidParamsCancelPreviousBuilding`, `DeployByTagOrUuidParamsCancelPreviousNone` and `DeployByTagOrUuidParamsCancelPreviousQueued`.
- Add `UseShell` to the create and update scheduled task bodies for applications and services, and to `ScheduledTask`.
- Add `ConsecutiveFailures`, `DisabledReason` and `FailingSince` to `ScheduledTask`.
- Add `IsMcp` to `ApplicationDeploymentQueue`.
- Update the `IsShownOnce` documentation: a lock is permanent, and a new value can still replace a locked one.

## v0.7.0, 2026-11-03

- Breaking: the shared env write calls now take a JSON body. `CreateProjectSharedEnv`, `CreateServerSharedEnv`, `CreateEnvironmentSharedEnv`, `UpdateProjectSharedEnv`, `UpdateServerSharedEnv`, `UpdateEnvironmentSharedEnv` and `UpdateTeamSharedEnv` gain a `JSONRequestBody` parameter before the request editors. The same applies to the matching `WithResponse` methods on `Client` and `ClientWithResponses` and to the `New...Request` functions. Migration: pass the new body, for example `CreateProjectSharedEnvJSONRequestBody`.
- Breaking: `CreateTeamSharedEnvJSONBody` is removed.
- Breaking: `CreateSecretManagerIntegrationTokenResponse.JSON400` and `GetJSON400` are removed. The response now has `JSON201` and `GetJSON201`.
- Add DNS record calls for applications and services: `GetApplicationDns`, `CreateApplicationDnsRecord`, `ReplaceApplicationDnsRecord`, `ReleaseApplicationDnsRecord`, `GetServiceDns`, `CreateServiceDnsRecord`, `ReplaceServiceDnsRecord` and `ReleaseServiceDnsRecord`, plus `ListDnsZones`. New types include `ManagedDnsRecord`, `ManagedDnsRecordType`, `CreateDnsRecordRequest` and `DnsRecordConflict`.
- Add integration token calls: `ListIntegrationTokens`, `GetIntegrationTokenByUuid`, `UpdateIntegrationTokenByUuid`, `DeleteIntegrationTokenByUuid` and `SyncIntegrationTokenZones`, with the `IntegrationToken` type, `IntegrationTokenProvider` and `IntegrationTokenCapabilities`.
- Add secret manager calls: `ListSecretManagerKeys`, `GetSecretManagerSource`, `SetSecretManagerSource`, `RemoveSecretManagerSource`, `AddSecretManagerReference` and `ImportSecretManagerReferences`.
- Add `AutomaticDns`, `Capabilities` and `ProxiedDns` to `CreateSecretManagerIntegrationTokenJSONBody` and its `JSONRequestBody` alias.
- Add `GitHttpsUsername` to `Application`, and `GitHttpsUsername` and `GitHttpsPassword` to `CreatePublicApplicationJSONBody` and its `JSONRequestBody` alias.
- Every new call is also added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add the methods.

## v0.6.0, 2026-10-29

- Breaking: `ServerSetting.IsLogdrainHighlightEnabled` and `ServerSetting.LogdrainHighlightProjectId` are removed. The spec no longer documents the Highlight log drain. Callers that read these fields must stop.
- Breaking: `IsPreview` is removed from `CreateEnvByServiceUuidJSONBody`, `UpdateEnvByServiceUuidJSONBody` and their `JSONRequestBody` aliases. Callers that set it must stop.
- Breaking: the `Data` element struct of `UpdateEnvsByServiceUuidJSONBody` and `UpdateEnvsByServiceUuidJSONRequestBody` loses its `IsPreview` field, so it is a different anonymous struct type. Code that names that type must change.

## v0.5.1, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.5.0, 2026-10-27

- Breaking: `EnvironmentName` and `EnvironmentUuid` change from `string` to `*string` in the `JSONBody` and `JSONRequestBody` types of every create call for databases (`CreateDatabasePostgresqlJSONBody`, `CreateDatabaseMysqlJSONBody`, `CreateDatabaseRedisJSONBody` and the other engines) and applications (`CreatePublicApplicationJSONBody`, `CreateDockerfileApplicationJSONBody`, `CreateDockerimageApplicationJSONBody` and the other application types). Migration: assign a pointer, for example `&name`, and set only the one the spec requires.
- Breaking: `ListDatabasesResponse.JSON200` is now `*[]Database` and `GetDatabaseByUuidResponse.JSON200` is now `*Database`. Both were `*string`. The same change applies to the `GetJSON200` methods. Migration: read the typed value instead of parsing the string.
- Breaking: `ListResourcesResponse.JSON200` is now `*[]ListResources200JSONResponseBody_Item` instead of `*string`, with the matching `GetJSON200` change.
- Breaking: the 200 bodies of `GetS3StorageByUuidResponse`, `ListS3StoragesResponse` and `GetServerLogDrainsResponse` are different anonymous struct types, so code that names those types must change. The S3 structs gain `UsePathStyleEndpoint` and the log drain struct gains the Axiom domain field.
- Add the `Database` type, `DatabaseDatabaseType` and the constants `DatabaseDatabaseTypeStandalonePostgresql`, `DatabaseDatabaseTypeStandaloneMysql`, `DatabaseDatabaseTypeStandaloneMariadb`, `DatabaseDatabaseTypeStandaloneMongodb`, `DatabaseDatabaseTypeStandaloneRedis`, `DatabaseDatabaseTypeStandaloneKeydb`, `DatabaseDatabaseTypeStandaloneDragonfly`, `DatabaseDatabaseTypeStandaloneClickhouse` and `DatabaseDatabaseTypeStandaloneSqlite`.
- Add `UsePathStyleEndpoint` to `CreateS3StorageJSONBody`, `UpdateS3StorageByUuidJSONBody` and their `JSONRequestBody` aliases.
- Add `LogdrainAxiomDomain` to `ServerSetting`, `UpdateServerLogDrainsJSONBody` and `UpdateServerLogDrainsJSONRequestBody`.
- Add `GetHetznerServerTypesParams.Location`.
- Add the `N502` constant and `JSON502` fields with `GetJSON502` methods on the Hetzner list responses, `CreateHetznerServerResponse`, `CreateDigitaloceanServerResponse` and `CreateVultrServerResponse`.

## v0.4.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.4.1, 2026-10-26

- Doc comments on the `Content` field of `UpdateStorageByApplicationUuidJSONBody`, `UpdateStorageByDatabaseUuidJSONBody` and `UpdateStorageByServiceUuidJSONBody` now say that changing the content needs the deploy permission. They no longer mention files outside the resource directory. No code changes.

## v0.4.0, 2026-10-24

- `DeleteServiceByUuidParams.DeleteFromCoolifyOnly` is removed. Callers that set it must stop setting it.
- The anonymous `JSON200` struct (and `GetJSON200`) of `GetServerProxyResponse`, `SaveServerProxyConfigurationResponse` and `UpdateServerProxyResponse` gets a new `ProxyErrorPage` field. Code that names these struct types by hand must be updated.
- `DeleteServiceByUuidResponse` gets `JSON422` and `GetJSON422`.
- `UpdateServerProxyJSONBody` and `UpdateServerProxyJSONRequestBody` get `ProxyErrorPage`, a custom HTML error page for unknown hosts and maintenance mode.
- `UpdateServerByUuidJSONBody` and `UpdateServerByUuidJSONRequestBody` get `BackupCompressionCpuPercentage`, `ServerTimezone` and `WildcardDomain`. The new type `UpdateServerByUuidJSONBodyBackupCompressionCpuPercentage` has the values `N25`, `N50`, `N75` and `N100`, plus a `Valid` method.
- `PatchServiceApplicationByServiceAndAppUuidJSONBody` and its request body get `Redirect`. The new type `PatchServiceApplicationByServiceAndAppUuidJSONBodyRedirect` has the values `Both`, `NonWww` and `Www`, plus a `Valid` method.
- The application create and update bodies (`CreatePublicApplicationJSONBody`, `CreatePrivateGithubAppApplicationJSONBody`, `UpdateApplicationByUuidJSONBody` and the matching `JSONRequestBody` types) get `DockerfileTargetBuild`, `IncludeCoolifyDefaultVariables`, `IsContainerLabelReadonlyEnabled` and `RollingUpdateDrainSeconds`.
- `UpdateDatabaseByUuidJSONBody` gets `IncludeCoolifyDefaultVariables` and `IsLogDrainEnabled`. `UpdateServiceByUuidJSONBody` gets `IncludeCoolifyDefaultVariables`.
- `UpdateDatabaseBackupJSONBody` and its request body get `DisableLocalBackup`, which deletes the local backup file after the S3 upload.

## v0.3.0, 2026-10-21

- `EnableApi` is removed from the spec, so `(*Client).EnableApi`, `(*ClientWithResponses).EnableApiWithResponse`, `EnableApiResponse`, `NewEnableApiRequest` and `ParseEnableApiResponse` are gone, along with the matching `ClientInterface` and `ClientWithResponsesInterface` methods.
- `UpdatePrivateKeyJSONBody.PrivateKey` and `UpdatePrivateKeyJSONRequestBody.PrivateKey` change from `string` to `*string` and are now optional.
- Server log drain responses (`GetServerLogDrainsResponse`) and `UpdateServerLogDrainsJSONBody` get CloudWatch fields: `IsLogdrainCloudwatchEnabled`, `LogdrainCloudwatchGroup`, `LogdrainCloudwatchRegion` and `LogdrainCloudwatchStreamPrefix`. `ServerSetting` gets the same four.
- `ListApplicationRollbackImagesResponse` images get a `Source` field, typed `ListApplicationRollbackImages200JSONResponseBodyImagesSource` with `Local` and `Registry` values.
- New Hostinger server methods: `CreateHostingerServer`, `GetHostingerCatalog`, `GetHostingerDataCenters`, `GetHostingerPostInstallScripts`, `GetHostingerSshKeys` and `GetHostingerTemplates`, each with a `WithResponse` variant. Cloud token types get `CreateCloudTokenJSONBodyProviderHostinger` and `ListCloudTokens200JSONResponseBodyProviderHostinger`.
- New server transfer methods: `CheckServerImport`, `CompleteServerTransfer`, `GetServerTransferStatus`, `ImportServerTransferBundle` and `MigrateServerBetweenInstances`, with `WithBody` and `WithResponse` variants where the endpoint takes a body.
- Application create and update bodies and `Application` get `HttpBasicAuthHashAlgorithm` (`bcrypt` or `argon2id`), `HttpBasicAuthBcryptCost`, `HttpBasicAuthArgon2idMemoryCost` and `HttpBasicAuthArgon2idTimeCost`.
- Application, service and database update bodies get `RedactAllEnvValuesInLogs`. `ApplicationSetting` and `Service` carry it too.
- `CreateDatabaseBackupJSONBody`, `UpdateDatabaseBackupJSONBody`, `VolumeBackupScheduleRequest` and `VolumeBackupScheduleResponse` get `S3StorageUuids`.
- The development image and `go.mod` move to Go 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by `make sec`. The setup reference in the skill names the new version.

## v0.2.0, 2026-10-19

- `CreateServerDestinationResponse.JSON422` and its `GetJSON422` method are removed. The spec no longer documents a 422 response for creating a server destination.
- `ApplicationSetting` gets a new `IncludeCoolifyDefaultVariables` field.
- `ApplicationSetting` and the application create, update and patch request bodies (`CreateDockerfileApplicationJSONBody`, `CreateDockerfileApplicationJSONRequestBody`, `CreateDockerimageApplicationJSONBody`, `CreateDockerimageApplicationJSONRequestBody`, `CreatePrivateDeployKeyApplicationJSONBody`, `CreatePrivateDeployKeyApplicationJSONRequestBody`, `CreatePrivateGithubAppApplicationJSONBody`, `CreatePrivateGithubAppApplicationJSONRequestBody`, `CreatePublicApplicationJSONBody`, `CreatePublicApplicationJSONRequestBody`, `PatchServiceApplicationByServiceAndAppUuidJSONBody`, `PatchServiceApplicationByServiceAndAppUuidJSONRequestBody`, `UpdateApplicationByUuidJSONBody`, `UpdateApplicationByUuidJSONRequestBody`) get a new `IsPermanentRedirectEnabled` field, to pick permanent 301/308 redirects instead of the default temporary 302/307 ones.
- Response parsers for several endpoints, for example `CreateDockerfileApplicationWithResponse` and `ExecuteScheduledTaskByServiceUuidWithResponse`, now recognize an HTTP 403 status explicitly. The spec still defines no body for it, so parsing just stops without an error.
- Generated doc comments for several methods now state the permission a token needs. For example, `DeleteApplicationByUuidWithResponse` needs the write and deploy permissions, and `SetServiceStorageBackupScheduleWithResponse` needs the deploy permission when the body sets `stop_during_backup`.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The setup reference names Coolify Cloud's base URL, `https://app.coolify.io/api/v1`, for accounts on Coolify Cloud.

## v0.1.1, 2026-10-17

- Generated doc comments keep the API's own description text. The spec patch no longer rewrites dashes or wording in descriptions.
- `make sec` uses Semgrep 1.181.0. Its pinned requirements now hash every published file, so the development image also builds on arm64.

## v0.1.0, 2026-10-17

- Added `coolify`, a REST client generated with oapi-codegen from Coolify's OpenAPI 3.1.0 document, spec version 0.1, at https://raw.githubusercontent.com/coollabsio/coolify/main/openapi.json. It covers all 202 paths and 291 operations, including applications, deployments, databases, services, projects, servers, teams and security resources.
- Unformatted number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec, converts nullable type arrays and defines the missing 403 response component before regenerating. The spec is not committed.
- Named seven identical log-line query unions `LogTailLines` to expose generated helpers without changing their integer or `all` values. Description-only dash punctuation becomes commas.
- Added the `go-coolify` agent skill and plugin manifests for Claude Code and Codex.
