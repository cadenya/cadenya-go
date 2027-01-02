# Cadenya Go SDK reference

Every call takes a `context.Context` and returns an error; see README.md for usage patterns.

## accounts

Retrieves the current account for the token accessing the API

```go
client.Accounts().Retrieve(ctx context.Context, opts ...RequestOption) (*Account, error)
```
Clears cached remote secret values for the account

```go
client.Accounts().ClearRemoteSecretCache(ctx context.Context, opts ...RequestOption) error
```
Rotates the challenge token for the account

```go
client.Accounts().RotateChallengeToken(ctx context.Context, opts ...RequestOption) (*RotateChallengeTokenResponse, error)
```
Rotates the webhook signing key for the account

```go
client.Accounts().RotateWebhookSigningKey(ctx context.Context, opts ...RequestOption) (*RotateWebhookEventsHMACSecretResponse, error)
```

## api_keys

List API keys

```go
client.APIKeys().List(ctx context.Context, params *APIKeyListParams, opts ...RequestOption) (*Page[APIKey], error)
```
Create a new API key

```go
client.APIKeys().Create(ctx context.Context, params *APIKeyCreateParams, opts ...RequestOption) (*APIKey, error)
```
Get an API key by ID

```go
client.APIKeys().Retrieve(ctx context.Context, id string, opts ...RequestOption) (*APIKey, error)
```
Delete an API key

```go
client.APIKeys().Delete(ctx context.Context, id string, opts ...RequestOption) error
```
Update an API key

```go
client.APIKeys().Update(ctx context.Context, id string, params *APIKeyUpdateParams, opts ...RequestOption) (*APIKey, error)
```
Assign a workspace to an API key

```go
client.APIKeys().AddWorkspace(ctx context.Context, id string, params *APIKeyAddWorkspaceParams, opts ...RequestOption) (*APIKey, error)
```
Disable an API key

```go
client.APIKeys().Disable(ctx context.Context, id string, opts ...RequestOption) (*APIKey, error)
```
Enable an API key

```go
client.APIKeys().Enable(ctx context.Context, id string, opts ...RequestOption) (*APIKey, error)
```
Remove a workspace from an API key

```go
client.APIKeys().RemoveWorkspace(ctx context.Context, id string, params *APIKeyRemoveWorkspaceParams, opts ...RequestOption) (*APIKey, error)
```
Reveal an API key's token

```go
client.APIKeys().Reveal(ctx context.Context, id string, opts ...RequestOption) (*APIKey, error)
```
Rotate an API key

```go
client.APIKeys().Rotate(ctx context.Context, id string, opts ...RequestOption) (*APIKey, error)
```

## workspace_admin

Search account profiles

```go
client.WorkspaceAdmin().ListProfiles(ctx context.Context, params *WorkspaceAdminListProfilesParams, opts ...RequestOption) (*Page[Profile], error)
```
List all workspaces in the account

```go
client.WorkspaceAdmin().ListAccount(ctx context.Context, params *WorkspaceAdminListAccountParams, opts ...RequestOption) (*Page[Workspace], error)
```
Create a workspace

```go
client.WorkspaceAdmin().Create(ctx context.Context, params *WorkspaceAdminCreateParams, opts ...RequestOption) (*Workspace, error)
```
Get a workspace by ID

```go
client.WorkspaceAdmin().Retrieve(ctx context.Context, params *WorkspaceAdminRetrieveParams, opts ...RequestOption) (*Workspace, error)
```
Archive a workspace

```go
client.WorkspaceAdmin().Archive(ctx context.Context, params *WorkspaceAdminArchiveParams, opts ...RequestOption) error
```
Update a workspace

```go
client.WorkspaceAdmin().Update(ctx context.Context, params *WorkspaceAdminUpdateParams, opts ...RequestOption) (*Workspace, error)
```
List workspace members

```go
client.WorkspaceAdmin().ListMembers(ctx context.Context, params *WorkspaceAdminListMembersParams, opts ...RequestOption) (*Page[WorkspaceMember], error)
```
Add a member to a workspace

```go
client.WorkspaceAdmin().AddMember(ctx context.Context, params *WorkspaceAdminAddMemberParams, opts ...RequestOption) (*WorkspaceMember, error)
```
Remove a member from a workspace

```go
client.WorkspaceAdmin().RemoveMember(ctx context.Context, profileID string, params *WorkspaceAdminRemoveMemberParams, opts ...RequestOption) error
```

## trusted_endpoints

List trusted endpoints

```go
client.TrustedEndpoints().List(ctx context.Context, params *TrustedEndpointListParams, opts ...RequestOption) (*Page[TrustedEndpoint], error)
```
Create a trusted endpoint

```go
client.TrustedEndpoints().Create(ctx context.Context, params *TrustedEndpointCreateParams, opts ...RequestOption) (*TrustedEndpoint, error)
```
Get a trusted endpoint by ID

```go
client.TrustedEndpoints().Retrieve(ctx context.Context, id string, opts ...RequestOption) (*TrustedEndpoint, error)
```
Delete a trusted endpoint

```go
client.TrustedEndpoints().Delete(ctx context.Context, id string, opts ...RequestOption) error
```
Verify a URL against the trusted endpoints

```go
client.TrustedEndpoints().Verify(ctx context.Context, params *TrustedEndpointVerifyParams, opts ...RequestOption) (*VerifyTrustedEndpointResponse, error)
```

## profiles

Retrieves the profile for the credentials accessing the API

```go
client.Profiles().Whoami(ctx context.Context, opts ...RequestOption) (*WhoamiResponse, error)
```

## workspaces

List workspaces

```go
client.Workspaces().List(ctx context.Context, params *WorkspaceListParams, opts ...RequestOption) (*Page[Workspace], error)
```
List the members of a workspace

```go
client.Workspaces().ListMembers(ctx context.Context, params *WorkspaceListMembersParams, opts ...RequestOption) (*Page[WorkspaceMember], error)
```
Get temporary workspace claim status

```go
client.Workspaces().RetrieveTemporary(ctx context.Context, workspaceID string, opts ...RequestOption) (*TemporaryWorkspace, error)
```

## agent_pools

List agent pools

```go
client.AgentPools().List(ctx context.Context, params *AgentPoolListParams, opts ...RequestOption) (*Page[AgentPool], error)
```
Create a new agent pool

```go
client.AgentPools().Create(ctx context.Context, params *AgentPoolCreateParams, opts ...RequestOption) (*AgentPool, error)
```
Get an agent pool by ID

```go
client.AgentPools().Retrieve(ctx context.Context, id string, params *AgentPoolRetrieveParams, opts ...RequestOption) (*AgentPool, error)
```
Delete an agent pool

```go
client.AgentPools().Delete(ctx context.Context, id string, params *AgentPoolDeleteParams, opts ...RequestOption) error
```
Update an agent pool

```go
client.AgentPools().Update(ctx context.Context, id string, params *AgentPoolUpdateParams, opts ...RequestOption) (*AgentPool, error)
```
Activate an agent pool

```go
client.AgentPools().Activate(ctx context.Context, id string, params *AgentPoolActivateParams, opts ...RequestOption) (*AgentPool, error)
```
Archive an agent pool

```go
client.AgentPools().Archive(ctx context.Context, id string, params *AgentPoolArchiveParams, opts ...RequestOption) (*AgentPool, error)
```
Deactivate an agent pool

```go
client.AgentPools().Deactivate(ctx context.Context, id string, params *AgentPoolDeactivateParams, opts ...RequestOption) (*AgentPool, error)
```
Unarchive an agent pool

```go
client.AgentPools().Unarchive(ctx context.Context, id string, params *AgentPoolUnarchiveParams, opts ...RequestOption) (*AgentPool, error)
```

## agents

List agents

```go
client.Agents().List(ctx context.Context, params *AgentListParams, opts ...RequestOption) (*Page[Agent], error)
```
Create a new agent

```go
client.Agents().Create(ctx context.Context, params *AgentCreateParams, opts ...RequestOption) (*Agent, error)
```
List feedback for an agent

```go
client.Agents().ListFeedback(ctx context.Context, agentID string, params *AgentListFeedbackParams, opts ...RequestOption) (*Page[ObjectiveFeedback], error)
```
List webhook deliveries

```go
client.Agents().ListWebhookDeliveries(ctx context.Context, agentID string, params *AgentListWebhookDeliveriesParams, opts ...RequestOption) (*Page[WebhookDelivery], error)
```
Add a shared memory layer assignment

```go
client.Agents().AddMemoryLayerAssignment(ctx context.Context, agentID string, params *AgentAddMemoryLayerAssignmentParams, opts ...RequestOption) (*Agent, error)
```
Remove a shared memory layer assignment

```go
client.Agents().RemoveMemoryLayerAssignment(ctx context.Context, agentID string, params *AgentRemoveMemoryLayerAssignmentParams, opts ...RequestOption) (*Agent, error)
```
Update a shared memory layer assignment

```go
client.Agents().UpdateMemoryLayerAssignment(ctx context.Context, agentID string, params *AgentUpdateMemoryLayerAssignmentParams, opts ...RequestOption) (*Agent, error)
```
Get an agent by ID

```go
client.Agents().Retrieve(ctx context.Context, id string, params *AgentRetrieveParams, opts ...RequestOption) (*Agent, error)
```
Delete an agent

```go
client.Agents().Delete(ctx context.Context, id string, params *AgentDeleteParams, opts ...RequestOption) error
```
Update an agent

```go
client.Agents().Update(ctx context.Context, id string, params *AgentUpdateParams, opts ...RequestOption) (*Agent, error)
```
Archive an agent

```go
client.Agents().Archive(ctx context.Context, id string, params *AgentArchiveParams, opts ...RequestOption) (*Agent, error)
```
Publish an agent

```go
client.Agents().Publish(ctx context.Context, id string, params *AgentPublishParams, opts ...RequestOption) (*Agent, error)
```
Unarchive an agent

```go
client.Agents().Unarchive(ctx context.Context, id string, params *AgentUnarchiveParams, opts ...RequestOption) (*Agent, error)
```
Unpublish an agent

```go
client.Agents().Unpublish(ctx context.Context, id string, params *AgentUnpublishParams, opts ...RequestOption) (*Agent, error)
```

## agents.judges

List agent judges

```go
client.Agents().Judges().List(ctx context.Context, params *AgentJudgeListParams, opts ...RequestOption) (*Page[AgentJudge], error)
```
Create an agent judge

```go
client.Agents().Judges().Create(ctx context.Context, params *AgentJudgeCreateParams, opts ...RequestOption) (*AgentJudge, error)
```
Get an agent judge

```go
client.Agents().Judges().Retrieve(ctx context.Context, id string, params *AgentJudgeRetrieveParams, opts ...RequestOption) (*AgentJudge, error)
```
Update an agent judge

```go
client.Agents().Judges().Update(ctx context.Context, id string, params *AgentJudgeUpdateParams, opts ...RequestOption) (*AgentJudge, error)
```
Run an enabled judge on an objective

```go
client.Agents().Judges().Run(ctx context.Context, id string, params *AgentJudgeRunParams, opts ...RequestOption) (*RunAgentJudgeResponse, error)
```
Archive an agent judge

```go
client.Agents().Judges().Archive(ctx context.Context, id string, params *AgentJudgeArchiveParams, opts ...RequestOption) (*AgentJudge, error)
```
Disable an agent judge

```go
client.Agents().Judges().Disable(ctx context.Context, id string, params *AgentJudgeDisableParams, opts ...RequestOption) (*AgentJudge, error)
```
Enable an agent judge

```go
client.Agents().Judges().Enable(ctx context.Context, id string, params *AgentJudgeEnableParams, opts ...RequestOption) (*AgentJudge, error)
```

## agents.schedules

List schedules

```go
client.Agents().Schedules().List(ctx context.Context, agentID string, params *AgentScheduleListParams, opts ...RequestOption) (*Page[AgentSchedule], error)
```
Create a new schedule

```go
client.Agents().Schedules().Create(ctx context.Context, agentID string, params *AgentScheduleCreateParams, opts ...RequestOption) (*AgentSchedule, error)
```
Get a schedule by ID

```go
client.Agents().Schedules().Retrieve(ctx context.Context, agentID string, id string, params *AgentScheduleRetrieveParams, opts ...RequestOption) (*AgentSchedule, error)
```
Delete a schedule

```go
client.Agents().Schedules().Delete(ctx context.Context, agentID string, id string, params *AgentScheduleDeleteParams, opts ...RequestOption) error
```
Update a schedule

```go
client.Agents().Schedules().Update(ctx context.Context, agentID string, id string, params *AgentScheduleUpdateParams, opts ...RequestOption) (*AgentSchedule, error)
```
Archive a schedule

```go
client.Agents().Schedules().Archive(ctx context.Context, agentID string, id string, params *AgentScheduleArchiveParams, opts ...RequestOption) (*AgentSchedule, error)
```
Pause a schedule

```go
client.Agents().Schedules().Pause(ctx context.Context, agentID string, id string, params *AgentSchedulePauseParams, opts ...RequestOption) (*AgentSchedule, error)
```
Resume a schedule

```go
client.Agents().Schedules().Resume(ctx context.Context, agentID string, id string, params *AgentScheduleResumeParams, opts ...RequestOption) (*AgentSchedule, error)
```

## agents.skills

List skills

```go
client.Agents().Skills().List(ctx context.Context, agentID string, params *AgentSkillListParams, opts ...RequestOption) (*Page[AgentSkill], error)
```
Create a new skill

```go
client.Agents().Skills().Create(ctx context.Context, agentID string, params *AgentSkillCreateParams, opts ...RequestOption) (*AgentSkillDetail, error)
```
Get a skill by ID

```go
client.Agents().Skills().Retrieve(ctx context.Context, agentID string, id string, params *AgentSkillRetrieveParams, opts ...RequestOption) (*AgentSkillDetail, error)
```
Delete a skill

```go
client.Agents().Skills().Delete(ctx context.Context, agentID string, id string, params *AgentSkillDeleteParams, opts ...RequestOption) error
```
Update a skill

```go
client.Agents().Skills().Update(ctx context.Context, agentID string, id string, params *AgentSkillUpdateParams, opts ...RequestOption) (*AgentSkillDetail, error)
```

## agents.variations

List variations

```go
client.Agents().Variations().List(ctx context.Context, agentID string, params *AgentVariationListParams, opts ...RequestOption) (*Page[AgentVariation], error)
```
Create a new variation

```go
client.Agents().Variations().Create(ctx context.Context, agentID string, params *AgentVariationCreateParams, opts ...RequestOption) (*AgentVariation, error)
```
Get a variation by ID

```go
client.Agents().Variations().Retrieve(ctx context.Context, agentID string, id string, params *AgentVariationRetrieveParams, opts ...RequestOption) (*AgentVariation, error)
```
Delete a variation

```go
client.Agents().Variations().Delete(ctx context.Context, agentID string, id string, params *AgentVariationDeleteParams, opts ...RequestOption) error
```
Update a variation

```go
client.Agents().Variations().Update(ctx context.Context, agentID string, id string, params *AgentVariationUpdateParams, opts ...RequestOption) (*AgentVariation, error)
```
Add an assignment to a variation

```go
client.Agents().Variations().AddAssignment(ctx context.Context, agentID string, variationID string, params *AgentVariationAddAssignmentParams, opts ...RequestOption) (*AgentVariation, error)
```
Assign a skill to a variation

```go
client.Agents().Variations().AddSkill(ctx context.Context, agentID string, variationID string, params *AgentVariationAddSkillParams, opts ...RequestOption) (*AgentVariation, error)
```
Remove an assignment from a variation

```go
client.Agents().Variations().RemoveAssignment(ctx context.Context, agentID string, variationID string, params *AgentVariationRemoveAssignmentParams, opts ...RequestOption) (*AgentVariation, error)
```
Remove a skill assignment from a variation

```go
client.Agents().Variations().RemoveSkill(ctx context.Context, agentID string, variationID string, params *AgentVariationRemoveSkillParams, opts ...RequestOption) (*AgentVariation, error)
```
Update a variation's skill assignment

```go
client.Agents().Variations().UpdateSkill(ctx context.Context, agentID string, variationID string, params *AgentVariationUpdateSkillParams, opts ...RequestOption) (*AgentVariation, error)
```

## ai_provider_keys

List AI provider keys

```go
client.AIProviderKeys().List(ctx context.Context, params *AIProviderKeyListParams, opts ...RequestOption) (*Page[AIProviderKey], error)
```
Create a new AI provider key

```go
client.AIProviderKeys().Create(ctx context.Context, params *AIProviderKeyCreateParams, opts ...RequestOption) (*AIProviderKey, error)
```
Get an AI provider key by ID

```go
client.AIProviderKeys().Retrieve(ctx context.Context, id string, params *AIProviderKeyRetrieveParams, opts ...RequestOption) (*AIProviderKey, error)
```
Delete an AI provider key

```go
client.AIProviderKeys().Delete(ctx context.Context, id string, params *AIProviderKeyDeleteParams, opts ...RequestOption) error
```
Update an AI provider key

```go
client.AIProviderKeys().Update(ctx context.Context, id string, params *AIProviderKeyUpdateParams, opts ...RequestOption) (*AIProviderKey, error)
```

## models

Create a model

```go
client.Models().Create(ctx context.Context, aiProviderKeyID string, params *ModelCreateParams, opts ...RequestOption) (*Model, error)
```
List models

```go
client.Models().List(ctx context.Context, params *ModelListParams, opts ...RequestOption) (*Page[Model], error)
```
Get a model by ID

```go
client.Models().Retrieve(ctx context.Context, id string, params *ModelRetrieveParams, opts ...RequestOption) (*Model, error)
```
Update a model

```go
client.Models().Update(ctx context.Context, id string, params *ModelUpdateParams, opts ...RequestOption) (*Model, error)
```
Disable a model

```go
client.Models().Disable(ctx context.Context, id string, params *ModelDisableParams, opts ...RequestOption) (*Model, error)
```
Enable a model

```go
client.Models().Enable(ctx context.Context, id string, params *ModelEnableParams, opts ...RequestOption) (*Model, error)
```
Swap models on agent variations

```go
client.Models().SwapOnVariations(ctx context.Context, params *ModelSwapOnVariationsParams, opts ...RequestOption) error
```

## memory_layers

List memory layers

```go
client.MemoryLayers().List(ctx context.Context, params *MemoryLayerListParams, opts ...RequestOption) (*Page[MemoryLayer], error)
```
Create a new memory layer

```go
client.MemoryLayers().Create(ctx context.Context, params *MemoryLayerCreateParams, opts ...RequestOption) (*MemoryLayer, error)
```
Get a memory layer by ID

```go
client.MemoryLayers().Retrieve(ctx context.Context, id string, params *MemoryLayerRetrieveParams, opts ...RequestOption) (*MemoryLayer, error)
```
Delete a memory layer

```go
client.MemoryLayers().Delete(ctx context.Context, id string, params *MemoryLayerDeleteParams, opts ...RequestOption) error
```
Update a memory layer

```go
client.MemoryLayers().Update(ctx context.Context, id string, params *MemoryLayerUpdateParams, opts ...RequestOption) (*MemoryLayer, error)
```

## memory_layers.entries

List memory entries

```go
client.MemoryLayers().Entries().List(ctx context.Context, memoryLayerID string, params *MemoryEntryListParams, opts ...RequestOption) (*Page[MemoryEntry], error)
```
Create a new memory entry

```go
client.MemoryLayers().Entries().Create(ctx context.Context, memoryLayerID string, params *MemoryEntryCreateParams, opts ...RequestOption) (*MemoryEntryDetail, error)
```
Get a memory entry by ID

```go
client.MemoryLayers().Entries().Retrieve(ctx context.Context, memoryLayerID string, id string, params *MemoryEntryRetrieveParams, opts ...RequestOption) (*MemoryEntryDetail, error)
```
Delete a memory entry

```go
client.MemoryLayers().Entries().Delete(ctx context.Context, memoryLayerID string, id string, params *MemoryEntryDeleteParams, opts ...RequestOption) error
```
Update a memory entry

```go
client.MemoryLayers().Entries().Update(ctx context.Context, memoryLayerID string, id string, params *MemoryEntryUpdateParams, opts ...RequestOption) (*MemoryEntryDetail, error)
```

## objectives

List objectives

```go
client.Objectives().List(ctx context.Context, params *ObjectiveListParams, opts ...RequestOption) (*Page[Objective], error)
```
Create a new objective

```go
client.Objectives().Create(ctx context.Context, params *ObjectiveCreateParams, opts ...RequestOption) (*Objective, error)
```
Get an objective by ID

```go
client.Objectives().Retrieve(ctx context.Context, id string, params *ObjectiveRetrieveParams, opts ...RequestOption) (*Objective, error)
```
List objective context windows

```go
client.Objectives().ListContextWindows(ctx context.Context, objectiveID string, params *ObjectiveListContextWindowsParams, opts ...RequestOption) (*Page[ObjectiveContextWindow], error)
```
Get objective context usage

```go
client.Objectives().RetrieveDiagnostics(ctx context.Context, objectiveID string, params *ObjectiveRetrieveDiagnosticsParams, opts ...RequestOption) (*GetObjectiveDiagnosticsResponse, error)
```
List objective elicitations

```go
client.Objectives().ListElicitations(ctx context.Context, objectiveID string, params *ObjectiveListElicitationsParams, opts ...RequestOption) (*Page[ObjectiveElicitation], error)
```
Get an objective elicitation by ID

```go
client.Objectives().RetrieveElicitation(ctx context.Context, objectiveID string, params *ObjectiveRetrieveElicitationParams, opts ...RequestOption) (*ObjectiveElicitation, error)
```
Respond to an elicitation

```go
client.Objectives().RespondToElicitation(ctx context.Context, objectiveID string, params *ObjectiveRespondToElicitationParams, opts ...RequestOption) (*ObjectiveElicitation, error)
```
List objective events

```go
client.Objectives().ListEvents(ctx context.Context, objectiveID string, params *ObjectiveListEventsParams, opts ...RequestOption) (*Page[ObjectiveEvent], error)
```
Get an objective event attachment

```go
client.Objectives().RetrieveEventAttachment(ctx context.Context, objectiveID string, eventID string, attachmentID string, params *ObjectiveRetrieveEventAttachmentParams, opts ...RequestOption) (*GetObjectiveEventAttachmentResponse, error)
```
Stream objective events

```go
client.Objectives().StreamEvents(ctx context.Context, objectiveID string, params *ObjectiveStreamEventsParams, opts ...RequestOption) (*Stream[ObjectiveEvent], error)
```
List feedback for an objective

```go
client.Objectives().ListFeedback(ctx context.Context, objectiveID string, params *ObjectiveListFeedbackParams, opts ...RequestOption) (*Page[ObjectiveFeedback], error)
```
Submit feedback for an objective

```go
client.Objectives().CreateFeedback(ctx context.Context, objectiveID string, params *ObjectiveCreateFeedbackParams, opts ...RequestOption) (*ObjectiveFeedback, error)
```
List objective queued actions

```go
client.Objectives().ListQueuedActions(ctx context.Context, objectiveID string, params *ObjectiveListQueuedActionsParams, opts ...RequestOption) (*Page[ObjectiveQueuedAction], error)
```
Remove a queued action

```go
client.Objectives().RemoveQueuedAction(ctx context.Context, objectiveID string, params *ObjectiveRemoveQueuedActionParams, opts ...RequestOption) (*ObjectiveQueuedAction, error)
```
List objective skills

```go
client.Objectives().ListSkills(ctx context.Context, objectiveID string, params *ObjectiveListSkillsParams, opts ...RequestOption) (*Page[ObjectiveSkill], error)
```
Get an objective skill

```go
client.Objectives().RetrieveSkill(ctx context.Context, objectiveID string, skillID string, params *ObjectiveRetrieveSkillParams, opts ...RequestOption) (*ObjectiveSkillDetail, error)
```
List objective tool calls

```go
client.Objectives().ListToolCalls(ctx context.Context, objectiveID string, params *ObjectiveListToolCallsParams, opts ...RequestOption) (*Page[ObjectiveToolCall], error)
```
Get an objective tool call by ID

```go
client.Objectives().RetrieveToolCall(ctx context.Context, objectiveID string, toolCallID string, params *ObjectiveRetrieveToolCallParams, opts ...RequestOption) (*ObjectiveToolCallWithResult, error)
```
Approve a tool call

```go
client.Objectives().ApproveToolCall(ctx context.Context, objectiveID string, toolCallID string, params *ObjectiveApproveToolCallParams, opts ...RequestOption) (*ObjectiveToolCall, error)
```
Deny a tool call

```go
client.Objectives().DenyToolCall(ctx context.Context, objectiveID string, toolCallID string, params *ObjectiveDenyToolCallParams, opts ...RequestOption) (*ObjectiveToolCall, error)
```
Set a bare tool call's content

```go
client.Objectives().SetToolCallContent(ctx context.Context, objectiveID string, toolCallID string, params *ObjectiveSetToolCallContentParams, opts ...RequestOption) (*ObjectiveToolCall, error)
```
List objective tools

```go
client.Objectives().ListTools(ctx context.Context, objectiveID string, params *ObjectiveListToolsParams, opts ...RequestOption) (*Page[ObjectiveTool], error)
```
Cancel an objective

```go
client.Objectives().Cancel(ctx context.Context, objectiveID string, params *ObjectiveCancelParams, opts ...RequestOption) (*Objective, error)
```
Compact an objective

```go
client.Objectives().Compact(ctx context.Context, objectiveID string, params *ObjectiveCompactParams, opts ...RequestOption) (*ObjectiveQueuedAction, error)
```
Continue an objective

```go
client.Objectives().Continue(ctx context.Context, objectiveID string, params *ObjectiveContinueParams, opts ...RequestOption) (*ContinueObjectiveResponse, error)
```
Interrupt an objective

```go
client.Objectives().Interrupt(ctx context.Context, objectiveID string, params *ObjectiveInterruptParams, opts ...RequestOption) (*ObjectiveEvent, error)
```
Create an objective and stream its events

```go
client.Objectives().CreateAndStream(ctx context.Context, params *ObjectiveCreateAndStreamParams, opts ...RequestOption) (*Stream[CreateAndStreamObjectiveResponse], error)
```

## revisions

List revisions

```go
client.Revisions().List(ctx context.Context, params *RevisionListParams, opts ...RequestOption) (*Page[Revision], error)
```
Propose a change

```go
client.Revisions().Create(ctx context.Context, params *RevisionCreateParams, opts ...RequestOption) (*RevisionDetail, error)
```
Get a revision by ID

```go
client.Revisions().Retrieve(ctx context.Context, id string, params *RevisionRetrieveParams, opts ...RequestOption) (*RevisionDetail, error)
```
Approve a proposed revision

```go
client.Revisions().Approve(ctx context.Context, id string, params *RevisionApproveParams, opts ...RequestOption) (*RevisionDetail, error)
```
Reject a proposed revision

```go
client.Revisions().Reject(ctx context.Context, id string, params *RevisionRejectParams, opts ...RequestOption) (*Revision, error)
```
Restore a revision

```go
client.Revisions().Restore(ctx context.Context, id string, params *RevisionRestoreParams, opts ...RequestOption) (*RevisionDetail, error)
```

## tool_search

Search for tools or tool sets

```go
client.ToolSearch().SearchOrSets(ctx context.Context, params *ToolSearchSearchOrSetsParams, opts ...RequestOption) (*SearchToolsOrToolSetsResponse, error)
```

## telemetry_destinations

List telemetry destinations

```go
client.TelemetryDestinations().List(ctx context.Context, params *TelemetryDestinationListParams, opts ...RequestOption) (*Page[TelemetryDestination], error)
```
Create a telemetry destination

```go
client.TelemetryDestinations().Create(ctx context.Context, params *TelemetryDestinationCreateParams, opts ...RequestOption) (*TelemetryDestination, error)
```
Get a telemetry destination

```go
client.TelemetryDestinations().Retrieve(ctx context.Context, id string, params *TelemetryDestinationRetrieveParams, opts ...RequestOption) (*TelemetryDestination, error)
```
Delete a telemetry destination

```go
client.TelemetryDestinations().Delete(ctx context.Context, id string, params *TelemetryDestinationDeleteParams, opts ...RequestOption) (*TelemetryDestination, error)
```
Update a telemetry destination

```go
client.TelemetryDestinations().Update(ctx context.Context, id string, params *TelemetryDestinationUpdateParams, opts ...RequestOption) (*TelemetryDestination, error)
```
Disable a telemetry destination

```go
client.TelemetryDestinations().Disable(ctx context.Context, id string, params *TelemetryDestinationDisableParams, opts ...RequestOption) (*TelemetryDestination, error)
```
Enable a telemetry destination

```go
client.TelemetryDestinations().Enable(ctx context.Context, id string, params *TelemetryDestinationEnableParams, opts ...RequestOption) (*TelemetryDestination, error)
```
Test a telemetry destination

```go
client.TelemetryDestinations().Test(ctx context.Context, params *TelemetryDestinationTestParams, opts ...RequestOption) (*TestTelemetryDestinationResponse, error)
```

## tenants

List tenants

```go
client.Tenants().List(ctx context.Context, params *TenantListParams, opts ...RequestOption) (*Page[Tenant], error)
```
Get a tenant by ID

```go
client.Tenants().Retrieve(ctx context.Context, id string, params *TenantRetrieveParams, opts ...RequestOption) (*Tenant, error)
```
Erase a tenant

```go
client.Tenants().Delete(ctx context.Context, id string, params *TenantDeleteParams, opts ...RequestOption) (*Tenant, error)
```
List a tenant's subjects

```go
client.Tenants().ListSubjects(ctx context.Context, tenantID string, params *TenantListSubjectsParams, opts ...RequestOption) (*Page[Subject], error)
```

## tool_sets

List tool sets

```go
client.ToolSets().List(ctx context.Context, params *ToolSetListParams, opts ...RequestOption) (*Page[ToolSet], error)
```
Create a new tool set

```go
client.ToolSets().Create(ctx context.Context, params *ToolSetCreateParams, opts ...RequestOption) (*ToolSet, error)
```
Get a tool set by ID

```go
client.ToolSets().Retrieve(ctx context.Context, id string, params *ToolSetRetrieveParams, opts ...RequestOption) (*ToolSet, error)
```
Delete a tool set

```go
client.ToolSets().Delete(ctx context.Context, id string, params *ToolSetDeleteParams, opts ...RequestOption) error
```
Update a tool set

```go
client.ToolSets().Update(ctx context.Context, id string, params *ToolSetUpdateParams, opts ...RequestOption) (*ToolSet, error)
```
Archive a tool set

```go
client.ToolSets().Archive(ctx context.Context, id string, params *ToolSetArchiveParams, opts ...RequestOption) (*ToolSet, error)
```
Sync a tool set

```go
client.ToolSets().Sync(ctx context.Context, id string, params *ToolSetSyncParams, opts ...RequestOption) error
```
Unarchive a tool set

```go
client.ToolSets().Unarchive(ctx context.Context, id string, params *ToolSetUnarchiveParams, opts ...RequestOption) (*ToolSet, error)
```
List tool set events

```go
client.ToolSets().ListEvents(ctx context.Context, toolSetID string, params *ToolSetListEventsParams, opts ...RequestOption) (*Page[ToolSetEvent], error)
```
Get consumed OpenAPI spec

```go
client.ToolSets().RetrieveOpenAPISpec(ctx context.Context, toolSetID string, params *ToolSetRetrieveOpenAPISpecParams, opts ...RequestOption) (*GetToolSetOpenAPISpecResponse, error)
```
List tool set usage

```go
client.ToolSets().ListUsage(ctx context.Context, toolSetID string, params *ToolSetListUsageParams, opts ...RequestOption) (*Page[ToolSetUsage], error)
```

## tool_sets.rules

List tool set rules

```go
client.ToolSets().Rules().List(ctx context.Context, toolSetID string, params *ToolSetRuleListParams, opts ...RequestOption) (*ListToolSetRulesResponse, error)
```
Create a tool set rule

```go
client.ToolSets().Rules().Create(ctx context.Context, toolSetID string, params *ToolSetRuleCreateParams, opts ...RequestOption) (*ToolRule, error)
```
Get a tool set rule by ID

```go
client.ToolSets().Rules().Retrieve(ctx context.Context, toolSetID string, id string, params *ToolSetRuleRetrieveParams, opts ...RequestOption) (*ToolRule, error)
```
Delete a tool set rule

```go
client.ToolSets().Rules().Delete(ctx context.Context, toolSetID string, id string, params *ToolSetRuleDeleteParams, opts ...RequestOption) error
```
Update a tool set rule

```go
client.ToolSets().Rules().Update(ctx context.Context, toolSetID string, id string, params *ToolSetRuleUpdateParams, opts ...RequestOption) (*ToolRule, error)
```

## tool_sets.secrets

List tool set secrets

```go
client.ToolSets().Secrets().List(ctx context.Context, toolSetID string, params *ToolSetSecretListParams, opts ...RequestOption) (*Page[ToolSetSecret], error)
```
Create a new tool set secret

```go
client.ToolSets().Secrets().Create(ctx context.Context, toolSetID string, params *ToolSetSecretCreateParams, opts ...RequestOption) (*ToolSetSecret, error)
```
Get a tool set secret by ID

```go
client.ToolSets().Secrets().Retrieve(ctx context.Context, toolSetID string, id string, params *ToolSetSecretRetrieveParams, opts ...RequestOption) (*ToolSetSecret, error)
```
Delete a tool set secret

```go
client.ToolSets().Secrets().Delete(ctx context.Context, toolSetID string, id string, params *ToolSetSecretDeleteParams, opts ...RequestOption) error
```
Update a tool set secret

```go
client.ToolSets().Secrets().Update(ctx context.Context, toolSetID string, id string, params *ToolSetSecretUpdateParams, opts ...RequestOption) (*ToolSetSecret, error)
```

## tool_sets.tools

List a tool set's skills

```go
client.ToolSets().Tools().ListSetSkills(ctx context.Context, params *ToolListSetSkillsParams, opts ...RequestOption) (*Page[ToolSetSkill], error)
```
Get a tool set's skill

```go
client.ToolSets().Tools().RetrieveSetSkill(ctx context.Context, id string, params *ToolRetrieveSetSkillParams, opts ...RequestOption) (*ToolSetSkill, error)
```
Omit a tool set's skill

```go
client.ToolSets().Tools().OmitSetSkill(ctx context.Context, id string, params *ToolOmitSetSkillParams, opts ...RequestOption) (*ToolSetSkill, error)
```
Restore a tool set's skill

```go
client.ToolSets().Tools().RestoreSetSkill(ctx context.Context, id string, params *ToolRestoreSetSkillParams, opts ...RequestOption) (*ToolSetSkill, error)
```
List tools

```go
client.ToolSets().Tools().List(ctx context.Context, toolSetID string, params *ToolListParams, opts ...RequestOption) (*Page[Tool], error)
```
Create a new tool

```go
client.ToolSets().Tools().Create(ctx context.Context, toolSetID string, params *ToolCreateParams, opts ...RequestOption) (*Tool, error)
```
Get a tool by ID

```go
client.ToolSets().Tools().Retrieve(ctx context.Context, toolSetID string, id string, params *ToolRetrieveParams, opts ...RequestOption) (*Tool, error)
```
Delete a tool

```go
client.ToolSets().Tools().Delete(ctx context.Context, toolSetID string, id string, params *ToolDeleteParams, opts ...RequestOption) error
```
Update a tool

```go
client.ToolSets().Tools().Update(ctx context.Context, toolSetID string, id string, params *ToolUpdateParams, opts ...RequestOption) (*Tool, error)
```
Omit a tool

```go
client.ToolSets().Tools().Omit(ctx context.Context, toolSetID string, id string, params *ToolOmitParams, opts ...RequestOption) (*Tool, error)
```
Restore a tool

```go
client.ToolSets().Tools().Restore(ctx context.Context, toolSetID string, id string, params *ToolRestoreParams, opts ...RequestOption) (*Tool, error)
```

## uploads

Create an upload

```go
client.Uploads().Create(ctx context.Context, params *UploadCreateParams, opts ...RequestOption) (*Upload, error)
```
Get an upload by ID

```go
client.Uploads().Retrieve(ctx context.Context, id string, params *UploadRetrieveParams, opts ...RequestOption) (*Upload, error)
```

## widget_sessions

List widget sessions

```go
client.WidgetSessions().List(ctx context.Context, params *WidgetSessionListParams, opts ...RequestOption) (*Page[WidgetSession], error)
```
Create a widget session

```go
client.WidgetSessions().Create(ctx context.Context, params *WidgetSessionCreateParams, opts ...RequestOption) (*WidgetSession, error)
```
Delete all of a tenant's widget sessions

```go
client.WidgetSessions().DeleteTenant(ctx context.Context, params *WidgetSessionDeleteTenantParams, opts ...RequestOption) (*DeleteTenantWidgetSessionsResponse, error)
```
Get a widget session by ID

```go
client.WidgetSessions().Retrieve(ctx context.Context, id string, params *WidgetSessionRetrieveParams, opts ...RequestOption) (*WidgetSession, error)
```
Delete a widget session

```go
client.WidgetSessions().Delete(ctx context.Context, id string, params *WidgetSessionDeleteParams, opts ...RequestOption) error
```
Revoke a widget session

```go
client.WidgetSessions().Revoke(ctx context.Context, id string, params *WidgetSessionRevokeParams, opts ...RequestOption) (*WidgetSession, error)
```

## widgets

List widgets

```go
client.Widgets().List(ctx context.Context, params *WidgetListParams, opts ...RequestOption) (*Page[Widget], error)
```
Create a new widget

```go
client.Widgets().Create(ctx context.Context, params *WidgetCreateParams, opts ...RequestOption) (*Widget, error)
```
Get a widget by ID

```go
client.Widgets().Retrieve(ctx context.Context, id string, params *WidgetRetrieveParams, opts ...RequestOption) (*Widget, error)
```
Delete a widget

```go
client.Widgets().Delete(ctx context.Context, id string, params *WidgetDeleteParams, opts ...RequestOption) error
```
Update a widget

```go
client.Widgets().Update(ctx context.Context, id string, params *WidgetUpdateParams, opts ...RequestOption) (*Widget, error)
```
Archive a widget

```go
client.Widgets().Archive(ctx context.Context, id string, params *WidgetArchiveParams, opts ...RequestOption) (*Widget, error)
```
Unarchive a widget

```go
client.Widgets().Unarchive(ctx context.Context, id string, params *WidgetUnarchiveParams, opts ...RequestOption) (*Widget, error)
```

## workspace_secrets

List workspace secrets

```go
client.WorkspaceSecrets().List(ctx context.Context, params *WorkspaceSecretListParams, opts ...RequestOption) (*Page[WorkspaceSecret], error)
```
Create a new workspace secret

```go
client.WorkspaceSecrets().Create(ctx context.Context, params *WorkspaceSecretCreateParams, opts ...RequestOption) (*WorkspaceSecret, error)
```
Get a workspace secret by ID

```go
client.WorkspaceSecrets().Retrieve(ctx context.Context, id string, params *WorkspaceSecretRetrieveParams, opts ...RequestOption) (*WorkspaceSecret, error)
```
Delete a workspace secret

```go
client.WorkspaceSecrets().Delete(ctx context.Context, id string, params *WorkspaceSecretDeleteParams, opts ...RequestOption) error
```
Update a workspace secret

```go
client.WorkspaceSecrets().Update(ctx context.Context, id string, params *WorkspaceSecretUpdateParams, opts ...RequestOption) (*WorkspaceSecret, error)
```

## webhooks

```go
VerifyWebhook(secret string, payload []byte, headers http.Header) error
UnwrapWebhook(secret string, payload []byte, headers http.Header) (*ObjectiveEventWebhookData, error)
client.Webhooks().Unwrap(payload []byte, headers http.Header) (*ObjectiveEventWebhookData, error)
```
