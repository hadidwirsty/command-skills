### Backend Request Handler (Go / Node / Python — same shape)
```go
func (h *Handler) CreateRequirement(c echo.Context) error {
    // 1. Parse & validate input (fail fast)
    var req CreateRequirementRequest
    if err := c.Bind(&req); err != nil { return badRequest(c, err) }
    if err := req.Validate(); err != nil { return badRequest(c, err) }

    // 2. Authorization check
    if !h.auth.CanCreate(c) { return forbidden(c) }

    // 3. Fetch dependencies (I/O)
    existing, err := h.store.GetByName(c.Request().Context(), req.Name)
    if err != nil { return internalError(c, err) }

    // 4. Pure business logic
    requirement, err := business.BuildRequirement(req, existing)
    if err != nil { return unprocessable(c, err) }

    // 5. Persist (I/O)
    if err := h.store.Save(c.Request().Context(), requirement); err != nil { return internalError(c, err) }

    // 6. Log + respond
    h.logger.Info("requirement created", "id", requirement.ID)
    return c.JSON(http.StatusCreated, requirement)
}
```
The same order — validate → authorize → fetch → pure logic → persist → respond — applies whether the handler is Express middleware, a FastAPI route, or a Django view.
