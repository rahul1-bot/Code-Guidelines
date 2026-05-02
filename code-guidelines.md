0. PYTHON VERSION AND TOOLING
    1. REQUIRED PYTHON VERSION: 3.14+
        1. All code MUST target Python 3.14 or later
        2. Leverage Python 3.14 features fully
    2. PYTHON 3.14 KEY FEATURES
        1. LAZY ANNOTATIONS (PEP 649): Forward references work natively without string quotes
        2. TYPE_CHECKING BUILT-IN (PEP 781): `TYPE_CHECKING` is a built-in constant
        3. Direct imports work for all type annotations - no special patterns needed
        4. PEP 695 GENERICS (Python 3.12+): Inline type parameters — `class Foo[T]:`, `def foo[T]():`, `type Alias = X`
        5. PEP 765: `SyntaxWarning` for `return`/`break`/`continue` in `finally` blocks
        6. PATHLIB ADDITIONS: `Path.copy()`, `Path.move()`, `Path.copy_into()`, `Path.move_into()`
        7. EXAMPLE:
            ```python
            from core.models import Coordinate, Action
            from core.sensors import SensorModel

            class MyClass:
                def __init__(self) -> None:
                    self._sensor: SensorModel = SensorModel()

                def process(self, coord: Coordinate) -> Action:
                    return "stay"
            ```
    3. TOOLING STACK
        1. LINTER/FORMATTER: ruff (Astral) - fastest, replaces Flake8/Black/isort
        2. TYPE CHECKER: pyright (Microsoft) - gold standard for conformance
        3. PACKAGE MANAGER: uv (Astral) - fastest Python package manager
        4. DATA VALIDATION: pydantic >= 2.13 (April 2026) — required for polymorphic_serialization, ascii_only StringConstraints, and full Python 3.14 lazy-annotation support
        5. SETTINGS / CONFIG: pydantic-settings >= 2.7 — separated from main pydantic since 2.x; required for env-driven configuration (BaseSettings)

1. WARNING: PYTHON STANDARDS - ABSOLUTE COMPLIANCE REQUIRED
    1. FILE STRUCTURE
        1. Use direct imports for all types (Python 3.14 lazy annotations handle forward references)
        2. ALL code MUST be in classes
        3. Exception: Callbacks, hooks, and pure utility functions may be standalone if architecturally appropriate
        4. NEVER use module-level constants - use class properties instead
        5. All code MUST follow proper OOP design with composition over inheritance
        6. MUST have `if __name__ == '__main__':` block (NOT generic `def main()`)
        7. Define `__all__` in every module to control public API exports
            ```python
            __all__: list[str] = ["ImageProcessor", "ProcessingConfig"]
            ```
        8. NO GLOBAL MUTABLE STATE: No mutable objects (lists, dicts, sets) at module level — ever
            1. Module-level mutable state creates invisible coupling and untraceable bugs
            2. If you need shared state, pass it explicitly via constructor injection
        9. CORRECT FILE STRUCTURE EXAMPLE:
            ```python
            import sys
            from pathlib import Path

            from pydantic import BaseModel, field_validator

            class ApplicationCore:
                def run(self) -> None:
                    processor: DataProcessor = DataProcessor()
                    result: ProcessingResult = processor.process_data()
                    print(result.summary)

            if __name__ == '__main__':
                app: ApplicationCore = ApplicationCore()
                app.run()
            ```
    2. CLASS DESIGN
        1. Prefer composition over inheritance
        2. Keep inheritance shallow (max 2 levels)
        3. Use composition for complex behavior
        4. Place related classes in the same file
        5. Follow SOLID principles, especially Single Responsibility
        6. Classes should be cohesive - all methods should work with the same data
        7. Avoid god classes that do everything
        8. Keep classes under 200 lines unless absolutely necessary
        9. Prefer many small classes over few large ones
        10. FLAT > NESTED: Prefer flat composition over deep inheritance chains
        11. Use concrete classes - only add abstractions when you have multiple implementations that need to be swappable
        12. ABSTRACTIONS VIA PROTOCOL (NOT ABC): Use `typing.Protocol` for interfaces — structural subtyping without inheritance
            1. ABC forces inheritance, contradicting composition-over-inheritance
            2. Protocol uses duck typing with type safety — any class with matching methods satisfies it automatically
            3. Protocol carries NO implementation — it is a contract only
            4. If you need shared behavior, use a concrete helper class injected via composition — not a base class
            5. SINGLE-CAPABILITY PROTOCOLS: Define one capability per Protocol, compose for richer contracts
                ```python
                from typing import Protocol

                class Exportable(Protocol):
                    def to_dict(self) -> dict[str, object]: ...

                class Loggable(Protocol):
                    @property
                    def log_label(self) -> str: ...

                class Measurable(Protocol):
                    @property
                    def size_bytes(self) -> int: ...

                class Persistable(Exportable, Measurable, Protocol):
                    pass
                ```
            6. EXPLICIT PROTOCOL INHERITANCE: Your classes MUST explicitly inherit Protocols for discoverability
                1. The class declaration line tells readers exactly which contracts the class satisfies
                2. Pyright verifies the class actually implements all Protocol methods
                3. Third-party classes you don't control still work implicitly via structural matching
                4. EXAMPLE:
                    ```python
                    from typing import override
                    from pydantic import BaseModel, ConfigDict
                    from project.protocols import Exportable, Loggable

                    class SalesRecord(Exportable, Loggable, BaseModel):
                        revenue: float
                        region: str
                        model_config = ConfigDict(frozen=True)

                        @override
                        def to_dict(self) -> dict[str, object]:
                            return self.model_dump()

                        @property
                        @override
                        def log_label(self) -> str:
                            return f"Sales({self.region})"

                        def is_profitable(self) -> bool:
                            return self.revenue > 0
                    ```
            7. PROPERTY PROTOCOLS — define data shape contracts, not just methods:
                ```python
                from typing import Protocol
                from datetime import datetime

                class HasTimestamp(Protocol):
                    @property
                    def created_at(self) -> datetime: ...

                class HasOwner(Protocol):
                    @property
                    def owner_id(self) -> str: ...

                class Auditable(HasTimestamp, HasOwner, Protocol):
                    pass
                ```
            8. PROTOCOL FILE STRUCTURE:
                1. Collect all project Protocols in a dedicated protocols.py at the package level
                2. Classes that satisfy Protocols import and inherit them — the import is documentation
                3. Enforcement happens at call sites and via @override — pyright verifies conformance
            9. WHEN TO USE PROTOCOL:
                1. A service/transformer accepts data from 2+ unrelated types
                2. You are building a library/framework others will extend
                3. You want to test with a fake/stub without inheritance
            10. WHEN NOT TO USE PROTOCOL:
                1. One concrete type, one consumer, no plans to extend — use the concrete type
                2. Internal private helpers
                3. Pydantic models talking to each other within the same module
                4. Do not create Protocols preemptively — create when the second consumer appears
        13. METHOD ORDERING INSIDE CLASSES (mandatory convention):
            1. `__init__`
            2. `@classmethod` factories
            3. Public methods (the API)
            4. `@property` methods
            5. Private helper methods (`_prefixed`)
            6. Dunder methods (`__str__`, `__eq__`, etc.)
        13a. NO BLANK LINE AFTER CLASS DEFINITION:
            1. NEVER leave an empty line immediately after `class Name:`
            2. The first class member must begin on the next indented line directly
            3. This applies to all class forms: regular classes, Pydantic models, service classes, and Protocol implementations
            4. EXAMPLE:
                ❌ **BAD - Empty line after class definition:**
                ```python
                class Model:

                    def __init__(self, arg: Config) -> None:
                        self._arg: Config = arg
                ```
                ✓ **GOOD - Class body starts immediately:**
                ```python
                class Model:
                    def __init__(self, arg: Config) -> None:
                        self._arg: Config = arg
                ```
        13b. `@override` DECORATOR — MANDATORY FOR ALL METHOD OVERRIDES:
            1. When overriding a parent method, ALWAYS mark it with `@override`
            2. When implementing a Protocol method via explicit inheritance, ALWAYS mark it with `@override`
            3. If the parent or Protocol renames or removes the method, pyright catches the orphaned override at type-check time
            4. Without `@override`, your method silently becomes dead code — zero warnings, zero errors
            5. Especially critical for `torch.nn.Module.forward()`, training loops, data loader overrides, and Protocol implementations
            6. `@override` on Protocol methods serves dual purpose: signals which methods are obligations vs own logic
            7. PARENT CLASS EXAMPLE:
                ```python
                from typing import override

                class BaseTrainer:
                    def compute_loss(self, output: torch.Tensor) -> torch.Tensor:
                        return output.mean()

                class CustomTrainer(BaseTrainer):
                    @override
                    def compute_loss(self, output: torch.Tensor) -> torch.Tensor:
                        return (output ** 2).mean()
                ```
            8. PROTOCOL EXAMPLE:
                ```python
                from typing import Protocol, override
                from pydantic import BaseModel, ConfigDict

                class Exportable(Protocol):
                    def to_dict(self) -> dict[str, object]: ...

                class InventoryRecord(Exportable, BaseModel):
                    sku: str
                    quantity: int
                    model_config = ConfigDict(frozen=True)

                    @override
                    def to_dict(self) -> dict[str, object]:
                        return self.model_dump()

                    def is_low_stock(self) -> bool:
                        return self.quantity < 10
                ```
        14. DEFENSIVE COPYING: Protect internal state from external mutation
            1. Copy mutable data received from outside in constructors
            2. Copy mutable internal state before returning it
            3. For numpy arrays use `.copy()`, for torch tensors use `.clone()`
            4. Pydantic `frozen=True` handles this for Pydantic models — this rule is for non-Pydantic classes
            5. EXAMPLE:
                ```python
                class DataBuffer:
                    def __init__(self, initial_data: list[float]) -> None:
                        self._data: list[float] = list(initial_data)

                    @property
                    def data(self) -> list[float]:
                        return list(self._data)
                ```
        15. COMPOSITION EXAMPLE:
            ```python
            from pydantic import BaseModel, ConfigDict

            class AttentionBlock:
                def forward(self, x: torch.Tensor) -> torch.Tensor:
                    pass

            class FFNBlock:
                def forward(self, x: torch.Tensor) -> torch.Tensor:
                    pass

            class TransformerLayer:
                def __init__(self) -> None:
                    self._attention: AttentionBlock = AttentionBlock()
                    self._ffn: FFNBlock = FFNBlock()

                def forward(self, x: torch.Tensor) -> torch.Tensor:
                    x = self._attention.forward(x)
                    x = self._ffn.forward(x)
                    return x
            ```
    3. DATA MODELING WITH PYDANTIC (EXTREMELY IMPORTANT)
        1. Use Pydantic `BaseModel` (NOT @dataclass) for all data structures
        2. Pydantic provides runtime type validation - crashes immediately on type errors
        3. Use `model_config = ConfigDict(frozen=True)` for immutable data (value objects)
        4. Model data hierarchies with proper composition
        5. Create clear boundaries between data and behavior
        6. NEVER use plain dicts/tuples where a proper Pydantic model would work
        7. Type all fields in models
        8. Use `Field()` for default values and validation
        9. Use `@field_validator` for field-level validation
        9b. Use `@model_validator(mode="after")` for cross-field validation
            1. `@field_validator` sees only one field — use it for single-field rules
            2. `@model_validator(mode="after")` sees the fully constructed model — use it when fields depend on each other
            3. EXAMPLE:
                ```python
                from pydantic import BaseModel, ConfigDict, model_validator

                class BoundingBox(BaseModel):
                    x_min: float
                    y_min: float
                    x_max: float
                    y_max: float
                    model_config = ConfigDict(frozen=True)

                    @model_validator(mode="after")
                    def validate_bounds(self) -> BoundingBox:
                        if self.x_max <= self.x_min:
                            raise ValueError(
                                f"x_max ({self.x_max}) must be greater than x_min ({self.x_min})"
                            )
                        if self.y_max <= self.y_min:
                            raise ValueError(
                                f"y_max ({self.y_max}) must be greater than y_min ({self.y_min})"
                            )
                        return self
                ```
        10. VALUE OBJECTS vs ENTITIES:
            1. Value Objects: Identity by value, immutable, use `frozen=True`
            2. Entities: Identity by ID, mutable, don't use frozen
            3. EXAMPLE:
                ```python
                from pydantic import BaseModel, ConfigDict

                class Point2D(BaseModel):
                    x: float
                    y: float
                    model_config = ConfigDict(frozen=True)

                class Experiment(BaseModel):
                    id: str
                    status: str
                    results: list[float]
                ```
        11. PYDANTIC vs TYPEDDICT - CRUCIAL DISTINCTION
        12. Use Pydantic `BaseModel` for DOMAIN OBJECTS (objects you control and can add behavior to):
            ```python
            from pydantic import BaseModel, ConfigDict, field_validator
            import numpy as np

            class BayerPattern(BaseModel):
                pattern: str
                offset_x: int
                offset_y: int
                model_config = ConfigDict(frozen=True)

                @field_validator('pattern')
                @classmethod
                def validate_pattern(cls, v: str) -> str:
                    if v not in {'RGGB', 'GRBG', 'GBRG', 'BGGR'}:
                        raise ValueError(f"Invalid pattern: {v}")
                    return v

                @field_validator('offset_x', 'offset_y')
                @classmethod
                def validate_offset(cls, v: int) -> int:
                    if v not in (0, 1):
                        raise ValueError(f"Offset must be 0 or 1, got {v}")
                    return v

                def extract_channel_mask(self, image_shape: tuple[int, int], channel: int) -> np.ndarray:
                    pass
            ```
        13. Use `TypedDict` for EXTERNAL DATA (dicts you don't control but need typing):
            ```python
            from typing import TypedDict

            class APIResponseDict(TypedDict):
                status: str
                data: dict[str, Any]
                timestamp: int

            class ConfigFileDict(TypedDict):
                host: str
                port: int
                debug: bool

            response: APIResponseDict = json.loads(api_response)
            config: ConfigFileDict = yaml.load(config_file)
            ```
        14. NEVER use TypedDict when you can use Pydantic BaseModel
        15. Key Trade-offs:
            1. TypedDict: Dict convenience + type hints, but NO runtime validation
            2. Pydantic: Runtime validation, better error messages, proper architecture
        16. When to use TypedDict:
            1. API responses (JSON you don't control)
            2. Configuration files (loaded as dict)
            3. Database rows (ORM returns dict format)
            4. Legacy interop (existing code expects dict)
        17. When to use Pydantic BaseModel (99% of cases):
            1. Domain objects (your business logic)
            2. Data that needs validation
            3. Objects that can have behavior
            4. Anything you architect yourself
        18. PYDANTIC INTELLIGENCE PRINCIPLES
            1. The Core Problem: Most models are just DUMB WRAPPERS without validation
            2. When to Make Models Smart:
                1. Has validation rules? → MUST be smart
                2. Has business logic? → MUST be smart
                3. Has domain behavior? → MUST be smart
                4. Just holds data with no rules? → Can stay simple
                5. Used in collections/comparisons? → Add appropriate dunders
            3. Domain Logic MUST Live in Domain Objects:
                1. Validation in `@field_validator`
                2. Business rules as methods
                3. Invariants enforced at creation
                4. Behavior related to the data domain
            4. Dunder Method Guidelines - USE WHEN ARCHITECTURALLY APPROPRIATE:
                1. `__str__`/`__repr__`: ALWAYS implement for debugging
                2. `__eq__`/`__hash__`: When used in sets/dicts or need comparison
                3. `__call__`: ONLY if "calling" the object has ONE OBVIOUS meaning
                4. `__getitem__`/`__setitem__`: ONLY for container-like objects
                5. `__len__`/`__contains__`: ONLY for collection-like objects
                6. `__iter__`/`__next__`: ONLY for iterable objects
                7. `__bool__`: When object has natural truthiness
                8. `__lt__`/`__le__`/`__gt__`/`__ge__`: For natural ordering
                9. DON'T use dunders as gimmicks - they must make ARCHITECTURAL sense!
            5. CRITICAL ARCHITECTURAL QUESTIONS:
                1. What IS this object conceptually?
                2. What operations make INTUITIVE sense?
                3. Then implement appropriate dunders
            6. The Rule: If you can't explain WHY the dunder makes sense in ONE sentence, don't use it!
        19. SMART vs SIMPLE PYDANTIC MODEL EXAMPLES:
            1. SIMPLE - Legitimately simple data holder:
                ```python
                from pydantic import BaseModel, ConfigDict

                class Point2D(BaseModel):
                    x: float
                    y: float
                    model_config = ConfigDict(frozen=True)

                    def distance_to(self, other: Point2D) -> float:
                        dx: float = self.x - other.x
                        dy: float = self.y - other.y
                        return (dx ** 2 + dy ** 2) ** 0.5
                ```
            2. SMART - Full validation and domain logic:
                ```python
                from pydantic import BaseModel, ConfigDict, field_validator
                import numpy as np

                class BayerPattern(BaseModel):
                    pattern: str
                    offset_x: int
                    offset_y: int
                    confidence: float
                    model_config = ConfigDict(frozen=True)

                    @field_validator('pattern')
                    @classmethod
                    def validate_pattern(cls, v: str) -> str:
                        valid_patterns: set[str] = {'RGGB', 'GRBG', 'GBRG', 'BGGR'}
                        if v not in valid_patterns:
                            raise ValueError(f"Invalid pattern: {v}. Must be one of {valid_patterns}")
                        return v

                    @field_validator('offset_x', 'offset_y')
                    @classmethod
                    def validate_offset(cls, v: int) -> int:
                        if v not in (0, 1):
                            raise ValueError(f"Offset must be 0 or 1, got {v}")
                        return v

                    @field_validator('confidence')
                    @classmethod
                    def validate_confidence(cls, v: float) -> float:
                        if not 0.0 <= v <= 1.0:
                            raise ValueError(f"Confidence must be in [0, 1], got {v}")
                        return v

                    def __str__(self) -> str:
                        return f"{self.pattern}@({self.offset_x},{self.offset_y})"

                    @property
                    def pattern_matrix(self) -> np.ndarray:
                        patterns: dict[str, np.ndarray] = {
                            'RGGB': np.array([[0, 1], [1, 2]]),
                            'GRBG': np.array([[1, 0], [2, 1]]),
                            'GBRG': np.array([[1, 2], [0, 1]]),
                            'BGGR': np.array([[2, 1], [1, 0]])
                        }
                        return patterns[self.pattern]

                    def extract_channel_mask(self, image_shape: tuple[int, int], channel: int) -> np.ndarray:
                        height, width = image_shape
                        mask: np.ndarray = np.zeros((height, width), dtype=bool)
                        pattern_matrix: np.ndarray = self.pattern_matrix

                        for y in range(height):
                            for x in range(width):
                                pattern_y: int = (y - self.offset_y) % 2
                                pattern_x: int = (x - self.offset_x) % 2
                                if pattern_matrix[pattern_y, pattern_x] == channel:
                                    mask[y, x] = True

                        return mask
                ```
        20. ANNOTATED CONSTRAINTS — `Annotated[Type, ...]` IS THE PREFERRED PATTERN
            1. For simple validation (length, pattern, range, ascii_only), use `Annotated` with `StringConstraints` / `Field`
            2. RESERVE `@field_validator` for cross-field invariants and complex business rules
            3. `Annotated` types are reusable, declarative, and live with the type definition
            4. NEW IN 2.13 (April 2026): `StringConstraints(ascii_only=True)` rejects non-ASCII strings — useful for IDs, tool names, identifiers that must survive JSON cleanly
            5. EXAMPLE — REPLACE field_validators WITH Annotated CONSTRAINTS:
                ```python
                from typing import Annotated
                from pydantic import BaseModel, ConfigDict, Field, StringConstraints

                type ToolName = Annotated[
                    str,
                    StringConstraints(min_length=1, max_length=64, pattern=r'^[a-z][a-z0-9_]*$'),
                ]
                type SessionId = Annotated[
                    str,
                    StringConstraints(min_length=8, max_length=64, ascii_only=True),
                ]
                type TimeoutSeconds = Annotated[int, Field(ge=1, le=300)]
                type Confidence = Annotated[float, Field(ge=0.0, le=1.0)]

                class RunPythonRequest(BaseModel):
                    code: str = Field(min_length=1, max_length=100_000)
                    timeout_seconds: TimeoutSeconds = 30
                    session_id: SessionId | None = None
                    model_config = ConfigDict(frozen=True)
                ```
            6. KEEP `@field_validator` ONLY FOR CROSS-FIELD OR COMPLEX INVARIANTS:
                ```python
                from pydantic import BaseModel, ConfigDict, field_validator, model_validator

                class TrainingConfig(BaseModel):
                    learning_rate: float
                    warmup_steps: int
                    total_steps: int
                    model_config = ConfigDict(frozen=True)

                    @model_validator(mode='after')
                    def validate_warmup_under_total(self) -> TrainingConfig:
                        if self.warmup_steps >= self.total_steps:
                            raise ValueError(
                                f"warmup_steps ({self.warmup_steps}) must be less than "
                                f"total_steps ({self.total_steps})"
                            )
                        return self
                ```
        21. DISCRIMINATED UNIONS — MANDATORY FOR VARIANT TYPES
            1. When a value can be one of N distinct kinds with different fields, use a discriminated union
            2. NEVER model variants as a single class with `Optional` fields — that pollutes every variant with fields irrelevant to it
            3. NEVER use class inheritance for variant types — discriminated unions are pure data, no inheritance
            4. The discriminator field MUST be a `Literal` type and MUST be present on every variant
            5. Compose with `match/case` + `assert_never` for exhaustive type-safe handling
            6. EXAMPLE — RESPONSE TYPES FOR A CODE EXECUTION TOOL:
                ```python
                from typing import Annotated, Literal, assert_never
                from pydantic import BaseModel, ConfigDict, Discriminator

                class SuccessResult(BaseModel):
                    kind: Literal["success"] = "success"
                    stdout: str
                    stderr: str
                    return_value: object | None
                    duration_ms: int
                    model_config = ConfigDict(frozen=True)

                class ErrorResult(BaseModel):
                    kind: Literal["error"] = "error"
                    stdout: str
                    stderr: str
                    exception_type: str
                    traceback: str
                    duration_ms: int
                    model_config = ConfigDict(frozen=True)

                class TimeoutResult(BaseModel):
                    kind: Literal["timeout"] = "timeout"
                    partial_stdout: str
                    elapsed_seconds: float
                    model_config = ConfigDict(frozen=True)

                type RunPythonResponse = Annotated[
                    SuccessResult | ErrorResult | TimeoutResult,
                    Discriminator("kind"),
                ]

                class ResponseHandler:
                    def format(self, response: RunPythonResponse) -> str:
                        match response:
                            case SuccessResult(stdout=out, duration_ms=ms):
                                return f"OK in {ms}ms: {out}"
                            case ErrorResult(exception_type=exc, traceback=tb):
                                return f"FAIL ({exc}): {tb}"
                            case TimeoutResult(elapsed_seconds=secs):
                                return f"TIMEOUT after {secs}s"
                            case unreachable:
                                assert_never(unreachable)
                ```
            7. Pyright narrows the type inside each `case` branch automatically
            8. Adding a fourth variant without updating the `match` block becomes a type error — refactor safety is built in
        22. `TypeAdapter` FOR NON-MODEL VALIDATION
            1. Use `TypeAdapter` when validating values that are not themselves Pydantic models — `list[X]`, `dict[str, X]`, unions, primitives
            2. CLEANER than wrapping in a throwaway `RootModel` for one-off validation
            3. Instantiate the adapter ONCE on the class and reuse — do not construct per-call
            4. EXAMPLE:
                ```python
                from pydantic import TypeAdapter

                type ToolNameList = list[ToolName]

                class ToolRegistry:
                    def __init__(self) -> None:
                        self._tool_names_adapter: TypeAdapter[ToolNameList] = TypeAdapter(ToolNameList)

                    def parse_tool_names(self, raw_json: bytes) -> ToolNameList:
                        return self._tool_names_adapter.validate_json(raw_json)
                ```
        23. `model_validate_json()` — CANONICAL JSON INGEST
            1. ALWAYS use `Model.model_validate_json(raw_bytes_or_str)` instead of `Model.model_validate(json.loads(raw))`
            2. Single pass through the Rust jiter parser; no intermediate Python dict allocation
            3. Materially faster for high-throughput JSON-RPC / MCP / API servers
            4. Same applies to `TypeAdapter.validate_json()` for non-model types
            5. EXAMPLE:
                ```python
                class MCPServer:
                    def handle_request(self, raw_json: bytes) -> RunPythonRequest:
                        return RunPythonRequest.model_validate_json(raw_json)
                ```
        24. `polymorphic_serialization` (PYDANTIC 2.13)
            1. NEW IN 2.13: Add `model_config = ConfigDict(polymorphic_serialization=True)` when using class hierarchies that need subclass field preservation during serialization
            2. PREFER discriminated unions (rule 21) over class hierarchies for variant types — they are cleaner, type-safer, and need no special config
            3. Reserve `polymorphic_serialization` for legitimate IS-A inheritance hierarchies that must serialize subclass fields when typed as a parent class
            4. EXAMPLE (use sparingly):
                ```python
                from pydantic import BaseModel, ConfigDict

                class BaseEvent(BaseModel):
                    timestamp: float
                    model_config = ConfigDict(polymorphic_serialization=True, frozen=True)

                class CodeExecutedEvent(BaseEvent):
                    duration_ms: int
                    success: bool
                ```
    4. MATCH/CASE PATTERN MATCHING
        1. Modern Python's most powerful feature - USE IT!
        2. WHEN TO USE MATCH/CASE:
            1. Complex branching logic - replacing ugly if/elif chains
            2. Type-based dispatch - different behavior for different types
            3. Value extraction - extracting values while matching patterns
            4. Exhaustive checking - ensuring all cases are covered
        3. WHEN NOT TO USE MATCH/CASE:
            1. Simple 2-case if/else - overkill for basic conditions
            2. Boolean logic - if/elif with `and`/`or` is clearer
            3. Range checks - `if value < 10:` is clearer than match
            4. Single pattern - just use if statement
        4. BASIC PATTERN MATCHING:
            1. BAD - Ugly if/elif chains:
                ```python
                def get_pattern_matrix(self, pattern: str) -> np.ndarray:
                    if pattern == 'RGGB':
                        return np.array([[0, 1], [1, 2]])
                    elif pattern == 'GRBG':
                        return np.array([[1, 0], [2, 1]])
                    elif pattern == 'GBRG':
                        return np.array([[1, 2], [0, 1]])
                    elif pattern == 'BGGR':
                        return np.array([[2, 1], [1, 0]])
                    else:
                        raise ValueError(f"Unknown pattern: {pattern}")
                ```
            2. GOOD - Clean match/case:
                ```python
                def get_pattern_matrix(self, pattern: str) -> np.ndarray:
                    match pattern:
                        case 'RGGB':
                            return np.array([[0, 1], [1, 2]])
                        case 'GRBG':
                            return np.array([[1, 0], [2, 1]])
                        case 'GBRG':
                            return np.array([[1, 2], [0, 1]])
                        case 'BGGR':
                            return np.array([[2, 1], [1, 0]])
                        case _:
                            raise ValueError(f"Unknown pattern: {pattern}")
                ```
        5. EXHAUSTIVE MATCHING WITH `Never` (type-safe catch-all):
            1. Use `typing.Never` + `assert_never` so pyright catches unhandled cases at type-check time
            2. `case _: raise ValueError` only fails at runtime — `assert_never` fails at type-check time
            ```python
            from typing import Never, Literal

            def assert_never(value: Never) -> Never:
                raise AssertionError(f"Unhandled value: {value}")

            def process_mode(mode: Literal["train", "eval", "test"]) -> None:
                match mode:
                    case "train":
                        pass
                    case "eval":
                        pass
                    case "test":
                        pass
                    case unreachable:
                        assert_never(unreachable)
            ```
    5. TYPE ANNOTATIONS (CRITICAL REQUIREMENT)
        1. EVERY SINGLE VARIABLE must have a type annotation
        2. This includes local variables, loop variables, list comprehensions, etc.
        3. Use modern syntax: `list[str]`, NOT `List[str]`
        4. Use pipe operator for unions: `str | None`, NOT `Optional[str]` or `Union[str, None]`
        5. Every function/method MUST have parameter and return types
        6. `__init__` methods MUST have `-> None` return type
        7. ALL methods returning nothing MUST have `-> None` annotation
        8. Type all lambda functions
        9. Type all comprehensions
        10. NEVER use `Any` and NEVER import it; derive precise types from the actual parameter/return structures instead
        11. Use Literal types instead of Enum for categorical values:
            ```python
            from typing import Literal

            BayerPatternType = Literal["RGGB", "GRBG", "GBRG", "BGGR"]

            def process_pattern(pattern: BayerPatternType) -> None:
                match pattern:
                    case "RGGB":
                        pass
            ```
        12. NEVER import these from typing:
            1. ❌ List - use `list` instead
            2. ❌ Dict - use `dict` instead
            3. ❌ Tuple - use `tuple` instead
            4. ❌ Set - use `set` instead
            5. ❌ Optional - use `| None` instead
            6. ❌ Union - use `|` instead
            7. ❌ TypeVar - superseded by PEP 695 inline syntax (`class Foo[T]:`)
            8. ❌ Generic - superseded by PEP 695 inline syntax (`class Foo[T]:`)
            9. ❌ TypeAlias - superseded by `type` statement (`type Vector = list[float]`)
            10. ❌ Callable, Sequence, Mapping, Iterator, Iterable - use `collections.abc.*` instead
            11. ❌ TypeGuard - use `TypeIs` instead (bidirectional narrowing)
        13. DO import these from typing (special forms ONLY):
            1. ✓ ClassVar (for class variables)
            2. ✓ Final (for constants)
            3. ✓ Literal (for literal types)
            4. ✓ cast (for type casting)
            5. ✓ overload (for overloaded methods)
            6. ✓ override (mark methods that override parent — pyright catches orphaned overrides)
            7. ✓ Never (for exhaustive match/case and functions that always raise)
            8. ✓ NoReturn (for functions that never return — e.g. sys.exit wrappers)
            9. ✓ Protocol (for structural subtyping interfaces — replaces ABC)
            10. ✓ TypeIs (for type narrowing in union checks — replaces TypeGuard)
            11. NOTE: TYPE_CHECKING is a built-in in Python 3.14 (no import needed, but rarely required due to lazy annotations)
        13b. DO import abstract container types from collections.abc (NOT typing):
            ```python
            from collections.abc import Callable, Sequence, Mapping, Iterator, Iterable, Generator
            ```
            1. `typing.Callable` etc. are legacy aliases pointing to `collections.abc` since Python 3.9
            2. Import from the canonical source — `typing` is for special forms only
        14. COMPREHENSIVE TYPE ANNOTATION EXAMPLE:
        ❌ **BAD - Missing types everywhere:**
        ```python
        class Calculator:
            def __init__(self):
                self.history = []

            def add(self, a, b):
                result = a + b
                self.history.append(result)
                return result

            def get_history(self):
                return [x for x in self.history if x > 0]
        ```
        ✓ **GOOD - Everything typed (PEP 695 inline generics):**
        ```python
        class Calculator[T: float]:
            def __init__(self) -> None:
                self._history: list[T] = []

            def add(self, a: T, b: T) -> T:
                result: T = a + b
                self._history.append(result)
                return result

            def get_positive_history(self) -> list[T]:
                return [value for value in self._history if value > 0]

            def process_items(self, items: list[T]) -> dict[str, T]:
                results: dict[str, T] = {}
                for index, item in enumerate(items):
                    key: str = f"item_{index}"
                    processed: T = self.add(item, item)
                    results[key] = processed
                return results
        ```
        15. PEP 695 GENERICS AND TYPE ALIASES (Python 3.12+):
            1. Use inline type parameters for generic classes: `class Foo[T]:`
            2. Use inline type parameters for generic functions: `def foo[T](x: T) -> T:`
            3. Use `type` statement for type aliases: `type Vector = list[float]`
            4. Use bounds with colon: `class Foo[T: float]:` (T must be float or subtype)
            5. Use constraints with tuple: `class Foo[T: (int, str)]:` (T must be exactly int or str)
            6. NEVER use `TypeVar()`, `Generic[]`, or `TypeAlias` — these are legacy pre-3.12 patterns
            7. EXAMPLES:
            ```python
            type Vector = list[float]
            type Matrix = list[list[float]]
            type ModelOutput[T] = dict[str, T]

            class DataPipeline[T: (np.ndarray, torch.Tensor)]:
                def __init__(self, data: T) -> None:
                    self._data: T = data

                def transform(self) -> T:
                    return self._data

            def first_element[T](items: list[T]) -> T:
                return items[0]
            ```
        16. `TypeIs` FOR TYPE NARROWING (Python 3.13+):
            1. Use `TypeIs[X]` to teach pyright that a boolean check narrows a union type
            2. True branch → narrows TO the type; False branch → narrows AWAY from the type
            3. NEVER use `TypeGuard` — `TypeIs` is strictly superior (bidirectional narrowing)
            4. Essential for ML code with `np.ndarray | torch.Tensor` unions
            5. EXAMPLE:
            ```python
            from typing import TypeIs

            class TensorProcessor:
                def _is_numpy(self, data: np.ndarray | torch.Tensor) -> TypeIs[np.ndarray]:
                    return isinstance(data, np.ndarray)

                def to_numpy(self, data: np.ndarray | torch.Tensor) -> np.ndarray:
                    if self._is_numpy(data):
                        return data  # pyright knows: np.ndarray ✓
                    return data.numpy()  # pyright knows: torch.Tensor ✓
            ```
    6. METHOD DESIGN
        1. Methods MUST have a SINGLE RESPONSIBILITY
        2. AVOID methods longer than 50-100 lines
        3. EXCEPTION: Mathematical algorithms or complex ML architectures may exceed 100 lines if they represent a single conceptual operation
        4. Break complex logic into smaller, well-named helper methods
        5. Helper methods MUST be prefixed with underscore `_`
        6. If a method does more than one thing, split it
        7. Methods should be named with verb phrases
        8. Method names should describe EXACTLY what they do
        9. Use guard clauses for early returns (invert conditions)
        10. Avoid deep nesting (max 3 levels)
        11. Extract complex logic into helper methods
        12. Merge related conditionals when readable
        13. Each method should have clear input/output contract
        14. PROPERTY vs METHOD:
            1. Use `@property` for cheap, pure computations (no side effects)
            2. Use methods for expensive operations or side effects
            3. EXAMPLE:
                ```python
                class ImageProcessor:
                    @property
                    def image_dimensions(self) -> tuple[int, int]:
                        return self._image.shape[:2]

                    def compute_histogram(self) -> np.ndarray:
                        return np.histogram(self._image, bins=256)
                ```
        14b. `@computed_field` vs `@property` IN PYDANTIC MODELS:
            1. `@property` — invisible to `.model_dump()` and `.model_dump_json()`
            2. `@computed_field` — included in serialization output
            3. Use `@computed_field` when the derived value must travel with the object (APIs, storage, logging)
            4. Use `@property` when the derived value is only for in-code convenience
            5. Decoration order: `@computed_field` above `@property`
            6. EXAMPLE:
                ```python
                from pydantic import BaseModel, ConfigDict, computed_field

                class EpochMetrics(BaseModel):
                    losses: list[float]
                    epoch: int
                    model_config = ConfigDict(frozen=True)

                    @computed_field
                    @property
                    def mean_loss(self) -> float:
                        return sum(self.losses) / len(self.losses) if self.losses else 0.0

                    @property
                    def is_first_epoch(self) -> bool:
                        return self.epoch == 0

                metrics: EpochMetrics = EpochMetrics(losses=[0.5, 0.3], epoch=1)
                metrics.model_dump()
                ```
                `{"losses": [0.5, 0.3], "epoch": 1, "mean_loss": 0.4}`
                `is_first_epoch` is not in output because it is a regular `@property`
        15. COMMAND-QUERY SEPARATION:
            1. Methods should either return a value (query) OR have side effects (command), not both
            2. EXAMPLE:
                ```python
                class Stack:
                    def top(self) -> int:
                        return self._items[-1]

                    def pop(self) -> None:
                        self._items.pop()
                ```
        16. @classmethod vs @staticmethod vs instance method (CRITICAL FOR 2026 PYTHON):
            1. Use instance methods as default (operates on self)
            2. Use @classmethod for factories and alternative constructors (modern pattern)
            3. AVOID @staticmethod - it's a code smell suggesting Single Responsibility violation
            4. If you need @staticmethod, create a separate class instead
            5. @staticmethod suggests the function doesn't belong in that class
            6. EXAMPLE:
            ✓ **GOOD - Factory pattern with @classmethod:**
            ```python
            from pydantic import BaseModel, ConfigDict
            from pathlib import Path
            import torch

            class Model(BaseModel):
                weights: dict[str, torch.Tensor]
                config: ModelConfig
                model_config = ConfigDict(frozen=True)

                @classmethod
                def from_pretrained(cls, path: Path) -> Model:
                    weights = torch.load(path / "weights.pt")
                    config = ModelConfig.load(path / "config.json")
                    return cls(weights=weights, config=config)

                @classmethod
                def from_config(cls, config: ModelConfig) -> Model:
                    weights = cls._initialize_weights(config)
                    return cls(weights=weights, config=config)

                @classmethod
                def _initialize_weights(cls, config: ModelConfig) -> dict[str, torch.Tensor]:
                    pass
            ```
            ❌ **BAD - @staticmethod code smell:**
            ```python
            class ImageProcessor:
                def process(self, image: np.ndarray) -> np.ndarray:
                    if not self._validate_dimensions(image):
                        raise ValueError("Invalid dimensions")
                    return self._transform(image)

                @staticmethod
                def _validate_dimensions(image: np.ndarray) -> bool:
                    return image.ndim == 3 and image.shape[2] == 3
            ```
            ✓ **GOOD - Separate validator class (Single Responsibility):**
            ```python
            class ImageValidator:
                def validate_dimensions(self, image: np.ndarray) -> None:
                    if image.ndim != 3:
                        raise ValueError(f"Expected 3D image, got {image.ndim}D")
                    if image.shape[2] != 3:
                        raise ValueError(f"Expected 3 channels, got {image.shape[2]}")

            class ImageProcessor:
                def __init__(self) -> None:
                    self._validator: ImageValidator = ImageValidator()

                def process(self, image: np.ndarray) -> np.ndarray:
                    self._validator.validate_dimensions(image)
                    return self._transform(image)
            ```
        17. EXAMPLE:
        ❌ **BAD - Method doing too many things:**
        ```python
        class UserService:
            def process_user(self, user_data: dict[str, Any]) -> str:
                if 'email' not in user_data:
                    return "Error: No email"

                email = user_data['email']
                if '@' not in email:
                    return "Error: Invalid email"

                name = user_data.get('name', 'Unknown')
                age = user_data.get('age', 0)

                if age < 18:
                    return "Error: Too young"

                user_id = hash(email) % 1000000

                print(f"Creating user: {name}")
                print(f"Email: {email}")
                print(f"Age: {age}")
                print(f"ID: {user_id}")

                return f"User {user_id} created"
        ```
        ✓ **GOOD - Single responsibility methods:**
        ```python
        from pydantic import BaseModel, ConfigDict

        class UserData(BaseModel):
            email: str
            name: str
            age: int
            model_config = ConfigDict(frozen=True)

        class UserValidator:
            def validate(self, user_data: UserData) -> ValidationResult:
                email_result: ValidationResult = self._validate_email(user_data.email)
                if not email_result.is_valid:
                    return email_result

                age_result: ValidationResult = self._validate_age(user_data.age)
                if not age_result.is_valid:
                    return age_result

                return ValidationResult(is_valid=True, message="Valid")

            def _validate_email(self, email: str) -> ValidationResult:
                if '@' not in email:
                    return ValidationResult(is_valid=False, message=f"Invalid email format: {email}")
                return ValidationResult(is_valid=True, message="Email valid")

            def _validate_age(self, age: int) -> ValidationResult:
                if age < 18:
                    return ValidationResult(is_valid=False, message=f"User must be 18 or older, got {age}")
                return ValidationResult(is_valid=True, message="Age valid")


        class UserService:
            def __init__(self) -> None:
                self._validator: UserValidator = UserValidator()
                self._id_generator: UserIdGenerator = UserIdGenerator()

            def create_user(self, user_data: UserData) -> UserCreationResult:
                validation_result: ValidationResult = self._validator.validate(user_data)
                if not validation_result.is_valid:
                    return UserCreationResult(success=False, message=validation_result.message)

                user_id: int = self._id_generator.generate_id(user_data.email)
                self._log_user_creation(user_data, user_id)

                return UserCreationResult(success=True, user_id=user_id, message="User created")

            def _log_user_creation(self, user_data: UserData, user_id: int) -> None:
                logger: UserLogger = UserLogger()
                logger.log_creation(user_data, user_id)
        ```
    7. NEVER NEST CODE
        1. Maximum 3 levels of nesting
        2. Use GUARD CLAUSES (invert conditions) for early returns
        3. Use EXTRACTION to pull complex logic into helper methods
        4. Merge related conditionals when possible
        5. GUARD CLAUSES EXAMPLE:
        ❌ **BAD - Nested hell:**
        ```python
        def process_image(self, image: np.ndarray) -> np.ndarray:
            if image is not None:
                if image.shape[0] > 0:
                    if image.dtype == np.float32:
                        if not np.isnan(image).any():
                            result = self._transform(image)
                            return result
                        else:
                            raise ValueError("NaN in image")
                    else:
                        raise ValueError("Wrong dtype")
                else:
                    raise ValueError("Empty image")
            else:
                raise ValueError("Image is None")
        ```
        ✓ **GOOD - Flat with guards:**
        ```python
        def process_image(self, image: np.ndarray) -> np.ndarray:
            if image is None:
                raise ValueError("Image cannot be None")
            if image.shape[0] == 0:
                raise ValueError(f"Image cannot be empty, got shape {image.shape}")
            if image.dtype != np.float32:
                raise ValueError(f"Expected float32, got {image.dtype}")
            if np.isnan(image).any():
                raise ValueError("Image contains NaN values. Check preprocessing step.")

            return self._transform(image)
        ```
        6. EXTRACTION EXAMPLE:
        ❌ **BAD - 200 line method:**
        ```python
        def train_epoch(self):
            pass
        ```
        ✓ **GOOD - Extracted:**
        ```python
        def train_epoch(self) -> None:
            batch: Batch = self._load_batch()
            output: torch.Tensor = self._forward_pass(batch)
            loss: torch.Tensor = self._compute_loss(output, batch.target)
            self._optimize(loss)
        ```
        7. MERGE CONDITIONALS:
        ❌ **BAD:**
        ```python
        if x > 0:
            if x < 100:
                process(x)
        ```
        ✓ **GOOD:**
        ```python
        if 0 < x < 100:
            process(x)
        ```
    8. VARIABLE NAMING
        1. NEVER use ALL_CAPS variables - EVER
        2. DO NOT CREATE `ENUM` - use Literal types instead
        3. Use snake_case for all variables and methods
        4. Be descriptive but concise
        5. Avoid abbreviations unless universally understood
        6. NO SINGLE LETTER VARIABLES except simple loop indices
        7. Variables should be named with noun phrases
        8. Boolean variables should be prefaced with is_, has_, should_, etc.
        9. Collections should be plural
        10. Avoid mental mapping (don't make readers translate names)
        11. EXAMPLE:
        ❌ **BAD naming:**
        ```python
        class DataProc:
            MAX_ITEMS = 100

            def proc(self, d):
                r = []
                for i in d:
                    if self.chk(i):
                        r.append(i)
                return r

            def chk(self, v):
                return v > 0
        ```
        ✓ **GOOD naming:**
        ```python
        class DataProcessor:
            @property
            def maximum_items(self) -> int:
                return 100

            def process_values(self, raw_values: list[float]) -> list[float]:
                valid_values: list[float] = []
                for value in raw_values:
                    if self._is_valid_value(value):
                        valid_values.append(value)
                return valid_values

            def _is_valid_value(self, value: float) -> bool:
                return value > 0
        ```
    9. NO COMMENTS WHATSOEVER
        0. WARNING: NO COMMENTS: WARNING
        1. NO DOCSTRINGS - never use triple quotes (`"""`)
        2. NO LINE COMMENTS - never use hash (`#`)
        3. NO MULTILINE COMMENTS - never
        4. NO TODO COMMENTS - never
        5. NO PYDANTIC `Field(description=...)` — descriptions are prose documentation; same rule applies
        6. Let the code be self-documenting through proper naming
        7. If you feel the need to comment, refactor the code instead
        8. Use method and variable names that explain intent
        9. Break complex logic into well-named methods
        10. WHY THIS RULE EXISTS — THE REASONING:
            1. AGILE SEQUENCING: Software is built iteratively. Code is the source of truth and lands first; documentation is a layer applied on top once the code stabilizes. Forcing prose upfront inverts the sequence — people write descriptions for code that is about to change, then never update them, and now you have lying metadata which is strictly worse than missing metadata
            2. CONTRACTS ARE NOT KNOWN UPFRONT: In agile development, you do not have the full requirements at authoring time. Fields get renamed, split, merged, removed across review cycles. Any prose tied to volatile fields is a maintenance liability. Wait for the contract to stabilize, then document it in a dedicated documentation PR with the full picture
            3. PR REVIEW WORKFLOW: Code goes through multiple rounds of review before reaching production. Reviewers focus on logic, not prose. Comments and external docs (READMEs, design docs, ADRs) are added in follow-up commits or separate documentation PRs after the implementation settles
            4. PROJECT VARIABILITY: Documentation conventions are highly subjective and vary by project, team, audience, and domain. A research notebook, an internal tool, and a public SDK have wildly different documentation needs. Hard-coding one prose style across all projects breeds inconsistency and bikeshedding in code review
            5. SELF-DOCUMENTING CODE IS THE PRIMARY DEFENSE: If a reader cannot understand what `code: str` means without a docstring, the variable name is the bug, not the missing docstring. Naming carries the contract; prose is a crutch for bad naming
            6. NO SUBJECTIVE EXCEPTIONS — RULES MUST BE BINARY: Any rule that admits a subjective threshold ("when is description needed?") imports that subjectivity into every code review. Reviewer A demands descriptions, reviewer B does not, author gets whiplash, PRs stall on prose disputes that produce zero signal. The simplest enforceable rule wins: no prose, period. A reviewer can verify compliance in five seconds without judgment
            7. WE ARE ALSO REVIEWERS: A guideline that makes authoring slightly more convenient at the cost of making reviewing significantly harder is a net loss across the team. Optimize for the reviewer, since every line is reviewed at least once and authored only once
            8. JSON-SCHEMA METADATA WITHOUT PROSE STILL WORKS: Pydantic-generated JSON Schema includes field names, types, constraints, defaults, and discriminator information without any prose. That schema is sufficient contract metadata for the vast majority of consumers. When a public-facing SDK or external API genuinely needs prose, write it in dedicated API reference documentation, not inline on every field
    10. STRING FORMATTING AND RESOURCES
        1. ALWAYS use f-strings for string formatting (most readable and performant)
        2. NEVER use .format() or % formatting
        3. ALWAYS use context managers for resource management
        4. EXAMPLE:
        ❌ **BAD:**
        ```python
        name = "Rahul"
        age = 23
        message = "{} is {} years old".format(name, age)

        file = open('data.txt')
        data = file.read()
        file.close()
        ```
        ✓ **GOOD:**
        ```python
        name: str = "Rahul"
        age: int = 23
        message: str = f"{name} is {age} years old"

        with open('data.txt') as file:
            data: str = file.read()
        ```
    11. NO TRAILING COMMAS
        1. NEVER add trailing commas in function definitions, function calls, collection literals, import lists, or model construction
        2. The final argument or item must not be followed by a comma before the closing bracket or parenthesis
        3. EXAMPLE:
        ❌ **BAD - Trailing comma after final argument:**
        ```python
        def some_function(
            self,
            arg_1: Model,
            arg_2: list[int],
            arg_3: DataLoader,
        ) -> None:
            pass
        ```
        ✓ **GOOD - Final argument ends cleanly:**
        ```python
        def some_function(
            self,
            arg_1: Model,
            arg_2: list[int],
            arg_3: DataLoader
        ) -> None:
            pass
        ```
    12. NO FLAG ARGUMENTS
        1. NEVER use boolean flag arguments
        2. Use separate methods or configuration objects
        3. EXAMPLE:
        ❌ **BAD:**
        ```python
        def process(self, data: np.ndarray, normalize: bool = False, augment: bool = False) -> np.ndarray:
            if normalize:
                data = self._normalize(data)
            if augment:
                data = self._augment(data)
            return data
        ```
        ✓ **GOOD:**
        ```python
        from pydantic import BaseModel

        class ProcessingConfig(BaseModel):
            normalize: bool
            augment: bool

        def process(self, data: np.ndarray, config: ProcessingConfig) -> np.ndarray:
            if config.normalize:
                data = self._normalize(data)
            if config.augment:
                data = self._augment(data)
            return data
        ```
        4. POLICY PATTERN - GRADUATING FROM INLINE GUARDS TO STRATEGY CLASSES
            1. Inline if-guards remain correct when a method enforces one or two stable validation rules that are unlikely to grow
            2. Extract each rule into a Protocol-conforming policy class when any of the following conditions hold
                1. Three or more conditional rules gate the same operation
                2. Rules must be configurable per environment, tenant, or user role
                3. Rules need to be swapped during testing with fakes or stubs
                4. New rules are expected to be added over time or as plugin extensions
                5. The domain has a recognised concept of policy (authorisation, access control, validation pipelines, augmentation stacks, training callbacks)
            3. When extracting to policies, honour the following contract
                1. Define a shared Protocol that captures the common method signature
                2. Each policy explicitly inherits the Protocol and marks implementation methods with @override
                3. Each policy has a single responsibility and raises a specific domain exception with contextual debugging hints on failure
                4. The orchestrator receives policies as a list injected via constructor and iterates them in deterministic order
            4. Do not apply the policy pattern to every conditional statement, single-use validations, or cases where ordering constraints make the list abstraction misleading
            5. EXAMPLE:
            ❌ **BAD - Boolean flags gating validation rules:**
            ```python
            class RequestHandler:
                def handle(
                    self,
                    user: User,
                    request: Request,
                    check_active: bool = True,
                    require_mfa: bool = True
                ) -> None:
                    if check_active and not user.is_active:
                        raise PermissionError(f"Inactive user: {user.user_id}")
                    if require_mfa and request.action == "delete" and not user.has_mfa:
                        raise PermissionError(f"MFA required for {user.user_id}")
                    self._dispatch(request)
            ```
            ✓ **GOOD - Protocol-based policies with composition:**
            ```python
            from typing import Protocol, override

            __all__: list[str] = [
                "RequestPolicy",
                "ActiveUserPolicy",
                "MfaRequiredPolicy",
                "RequestHandler"
            ]


            class RequestPolicy(Protocol):
                def apply(self, user: User, request: Request) -> None: ...


            class ActiveUserPolicy(RequestPolicy):
                @override
                def apply(self, user: User, request: Request) -> None:
                    if not user.is_active:
                        raise PermissionError(
                            f"Inactive user cannot submit request: user_id={user.user_id}. "
                            f"Activate the account before retrying."
                        )


            class MfaRequiredPolicy(RequestPolicy):
                def __init__(self, protected_actions: frozenset[str]) -> None:
                    self._protected_actions: frozenset[str] = protected_actions

                @override
                def apply(self, user: User, request: Request) -> None:
                    if request.action not in self._protected_actions:
                        return
                    if not user.has_mfa:
                        raise PermissionError(
                            f"MFA required for {request.action} by user_id={user.user_id}. "
                            f"Enrol an MFA device before retrying."
                        )


            class RequestHandler:
                def __init__(self, policies: list[RequestPolicy]) -> None:
                    self._policies: list[RequestPolicy] = list(policies)

                def handle(self, user: User, request: Request) -> None:
                    for policy in self._policies:
                        policy.apply(user, request)
                    self._dispatch(request)

                def _dispatch(self, request: Request) -> None:
                    pass
            ```
            6. Threshold rule: below three growing rules, inline guards are the superior choice; at or above three growing rules, policy extraction earns its ceremony in testability, configurability, and reviewability
    13. PATH HANDLING (CRITICAL FOR AI RESEARCH)
        1. ALWAYS use `pathlib.Path` for file and directory paths, NEVER strings
        2. Path objects are safer, cross-platform, and more expressive
        3. Use Path methods: `.exists()`, `.mkdir()`, `.glob()`, `.read_text()`, etc.
        4. Type all path parameters as `Path`, not `str`
        5. Convert string paths to Path immediately at boundaries
        6. EXAMPLE:
        ❌ **BAD - String paths:**
        ```python
        import os

        def load_data(data_dir: str) -> Data:
            if not os.path.exists(data_dir):
                os.makedirs(data_dir)

            config_path = os.path.join(data_dir, "config.json")
            with open(config_path) as f:
                config = json.load(f)

            return Data(config=config)
        ```
        ✓ **GOOD - pathlib.Path:**
        ```python
        from pathlib import Path

        def load_data(data_dir: Path) -> Data:
            if not data_dir.exists():
                data_dir.mkdir(parents=True, exist_ok=True)

            config_path: Path = data_dir / "config.json"
            config: dict[str, Any] = json.loads(config_path.read_text())

            return Data(config=config)
        ```
        6. Path operations are method calls, not function calls:
            ```python
            from pathlib import Path

            class DataLoader:
                def __init__(self, root: Path) -> None:
                    self._root: Path = root
                    self._data_dir: Path = root / "data"
                    self._model_dir: Path = root / "models"

                def load_dataset(self, name: str) -> Dataset:
                    dataset_path: Path = self._data_dir / f"{name}.pkl"

                    if not dataset_path.exists():
                        raise FileNotFoundError(
                            f"Dataset not found: {dataset_path}. "
                            f"Available: {list(self._data_dir.glob('*.pkl'))}"
                        )

                    return Dataset.load(dataset_path)
            ```
        7. PATH COPY AND MOVE (Python 3.14) — NO MORE `shutil`:
            1. Use `Path.copy()` / `Path.copy_into()` instead of `shutil.copy()`
            2. Use `Path.move()` / `Path.move_into()` instead of `shutil.move()`
            3. These return `Path` objects (composable), unlike shutil which returns strings
            4. NEVER `import shutil` for simple file copy/move operations
            ```python
            from pathlib import Path

            class CheckpointManager:
                def backup_checkpoint(self, source: Path, backup_dir: Path) -> Path:
                    return source.copy(backup_dir / source.name)

                def archive_model(self, model_path: Path, archive_dir: Path) -> Path:
                    return model_path.move(archive_dir / model_path.name)

                def collect_outputs(self, output_file: Path, target_dir: Path) -> Path:
                    return output_file.copy_into(target_dir)
            ```
    14. MULTIPLE RETURN VALUES
        1. For multiple return values, ALWAYS use Pydantic model, NEVER tuple
        2. Tuple unpacking is fragile and loses type safety
        3. Pydantic models are self-documenting and validated
        4. EXAMPLE:
        ❌ **BAD - Tuple unpacking (fragile):**
        ```python
        def compute_stats(data: np.ndarray) -> tuple[float, float, float]:
            return data.mean(), data.std(), np.median(data)

        mean, std, median = compute_stats(data)
        ```
        ✓ **GOOD - Pydantic model (self-documenting):**
        ```python
        from pydantic import BaseModel, ConfigDict

        class Statistics(BaseModel):
            mean: float
            std: float
            median: float
            model_config = ConfigDict(frozen=True)

        def compute_stats(data: np.ndarray) -> Statistics:
            return Statistics(
                mean=float(data.mean()),
                std=float(data.std()),
                median=float(np.median(data))
            )

        stats: Statistics = compute_stats(data)
        print(f"Mean: {stats.mean}, Std: {stats.std}")
        ```
        5. Benefits of Pydantic over tuples:
            1. Self-documenting - field names make intent clear
            2. Type-safe - can't accidentally swap order
            3. Validated - Pydantic validates types at runtime
            4. Extensible - can add fields without breaking existing code
            5. IDE support - autocomplete on field names
    15. CLEAN CODE PRINCIPLES
        1. Classes and methods should be small and focused
        2. Code should be DRY (Don't Repeat Yourself)
        3. Methods should do one thing and do it well
        4. Proper separation of concerns
        5. Proper encapsulation of behavior
        6. Avoid deep nesting of control structures
        7. Early returns for guard clauses
        8. Clear and consistent error handling
        9. Fail fast - validate inputs early with assertions
        10. Make the happy path obvious
        11. Handle edge cases explicitly
    16. LOGGING (KILL `print()` IN PRODUCTION CODE)
        1. `print()` is acceptable in throwaway scripts — NEVER in submitted or production code
        2. Use `loguru` — zero config, structured output, leveled filtering
        3. stdlib `logging` is a configuration nightmare — avoid it
        4. EXAMPLE:
        ```python
        from loguru import logger

        class TrainingPipeline:
            def train_epoch(self, epoch: int) -> EpochResult:
                logger.info(f"Starting epoch {epoch}")
                result: EpochResult = self._run_epoch(epoch)
                logger.info(f"Epoch {epoch} | loss={result.loss:.4f}")
                return result
        ```
    17. NO MUTABLE DEFAULT ARGUMENTS
        1. Mutable defaults (lists, dicts, sets) are shared across ALL calls — phantom bugs
        2. ALWAYS use `None` sentinel and create inside the method
        3. EXAMPLE:
        ```python
        def add_item(self, item: str, items: list[str] | None = None) -> list[str]:
            resolved_items: list[str] = items if items is not None else []
            resolved_items.append(item)
            return resolved_items
        ```
    18. PYTHONIC IDIOMS
        1. PREFER BUILT-IN OPERATIONS OVER MANUAL LOOPS:
            1. Use `any()`, `all()`, `sum()`, `min()`, `max()`, `sorted()`, `zip()`, `enumerate()`
            2. These are C-level implementations — faster and more readable
            3. Prefer comprehensions over `map()`/`filter()` with lambdas
            ```python
            has_nan: bool = any(math.isnan(v) for v in values)
            total: float = sum(weights)
            pairs: list[tuple[int, str]] = list(zip(indices, names))
            ```
        2. TRUTHINESS CONVENTIONS:
            1. Use truthiness for emptiness: `if items:` not `if len(items) > 0:`
            2. Use truthiness for zero/empty-string: `if count:` not `if count != 0:`
            3. Use `is None` / `is not None` for None checks — NEVER `== None`
            4. `is` checks identity (singleton), `==` can be overridden by `__eq__`
            ```python
            if items:                   # emptiness check
            if value is None:           # None check (NOT: if not value)
            if value is not None:       # existence check
            ```
        3. WALRUS OPERATOR `:=` FOR COMPUTE-AND-CHECK PATTERNS:
            1. Use `:=` when you compute a value and immediately check it — keeps computation and usage adjacent
            2. Prevents duplicated expensive calls in while-read loops
            3. Prevents stale variable bugs where an old temp variable drifts from its computation
            ```python
            # ✓ Compute-and-check — result stays scoped to its use
            if (result := self._try_inference(batch)) is not None:
                self._process_output(result)

            # ✓ While-read without duplicated call
            while (chunk := file.read(8192)):
                self._process_chunk(chunk)

            # ✓ Filter with expensive computation — compute once, test, keep
            valid_predictions: list[Prediction] = [
                pred
                for sample in dataset
                if (pred := self._predict(sample)).confidence > 0.9
            ]
            ```
    19. GENERATORS AND LAZY ITERATION - DECISION PATTERNS
        1. CONTRACT SELECTION
            1. Return type must honestly reflect iteration guarantees; choose the narrowest contract that matches real behaviour
            2. A function with yield produces a one-shot cursor and must be annotated as Iterator[T] unless the body also handles .send() or carries a terminal return value
            3. Annotate as Generator[Y, S, R] only when the coroutine protocol (send, return, throw) is actually used; otherwise Iterator[T] is the correct contract
            4. Annotate as Iterable[T] only when the function returns a container that supports repeated iteration, not a freshly-produced cursor
            5. Materialize to list[T] or tuple[T, ...] when callers require len(), indexing, slicing, or multiple iteration passes
        2. LAZY VERSUS EAGER - WHEN LAZINESS EARNS ITS COST
            1. Default to eager containers; switch to lazy iteration only under proven memory, latency, or unbounded-stream pressure
            2. Laziness pays when the dataset cannot fit in memory, the stream is unbounded, the per-item cost is high and may be short-circuited, or there is a single consumer
            3. Laziness costs when the data is small and fixed, multiple consumers need the same sequence, random access or length is required, or debugging traceability matters
            4. Generator expressions are the correct tool when a single-pass lazy transform immediately feeds another iterable consumer; list comprehensions are correct when the result is stored, reused, or indexed
        3. ONE-SHOT TRAP - THE RE-ITERATION BUG
            1. A generator returned from a method silently yields nothing on the second iteration; this is the most common production failure in generator-heavy code
            2. If the caller may iterate the result more than once, return a materialized collection or a zero-argument factory callable that produces a fresh iterator on each invocation
            3. Never return a generator from a public API where the one-shot contract is ambiguous or undocumented
            4. EXAMPLE:
            ❌ **BAD - Silent failure on second iteration:**
            ```python
            class MetricCollector:
                def collect_scores(self, samples: list[Sample]) -> Iterator[float]:
                    for sample in samples:
                        yield self._score(sample)

            collector: MetricCollector = MetricCollector()
            scores: Iterator[float] = collector.collect_scores(samples)
            maximum_score: float = max(scores)
            average_score: float = sum(scores) / len(samples)
            ```
            ✓ **GOOD - Honest contract matches caller needs:**
            ```python
            class MetricCollector:
                def collect_scores(self, samples: list[Sample]) -> list[float]:
                    return [self._score(sample) for sample in samples]

            collector: MetricCollector = MetricCollector()
            scores: list[float] = collector.collect_scores(samples)
            maximum_score: float = max(scores)
            average_score: float = sum(scores) / len(scores)
            ```
        4. BOUNDARY DISCIPLINE
            1. Generators belong inside a single service or pipeline layer; they must not cross module, class, or public API boundaries unless the one-shot contract is explicitly part of the published interface
            2. Internal helper methods may yield freely; public-facing methods materialize unless streaming is a documented feature with a declared consumer contract
            3. Consumer code receives collections by default; opting into streaming is an explicit choice, never an accident of return type
            4. When a public method exposes streaming intentionally, the docstring-free contract is carried by the return type annotation and the method name should signal streaming (stream_*, iter_*, yield_*)
        5. RESOURCE OWNERSHIP
            1. Any generator that opens a file, socket, connection, or lock must scope that resource with a with block inside the generator body
            2. Do not rely on garbage collection to close resources held by a suspended generator; timing is unspecified, platform-dependent, and leaks are silent
            3. Consumers that may terminate iteration early are responsible for calling .close() on the generator or wrapping it in contextlib.closing
            4. EXAMPLE:
            ❌ **BAD - Resource leaks on early consumer exit:**
            ```python
            class LogReader:
                def stream_lines(self, log_path: Path) -> Iterator[str]:
                    handle = log_path.open("r")
                    for line in handle:
                        yield line.rstrip()
            ```
            ✓ **GOOD - Resource scoped inside generator body:**
            ```python
            class LogReader:
                def stream_lines(self, log_path: Path) -> Iterator[str]:
                    with log_path.open("r") as handle:
                        for line in handle:
                            yield line.rstrip()
            ```
        6. COMPOSITION WITH YIELD FROM
            1. Delegate to a sub-iterable with yield from, never with a manual for loop that re-yields each value
            2. yield from forwards values, .send() inputs, exceptions, and terminal return values correctly; manual loops drop these signals silently
            3. Chain lazy transforms as generator expressions or yield from calls across pipeline stages; do not accumulate intermediate lists between stages unless a stage genuinely requires materialization
        7. STATE DISCIPLINE - PREFER STATELESS
            1. Prefer generators that map each input item to zero or more output items without accumulating state between iterations
            2. When accumulation is genuinely required, lift the state into an explicit class with a named method rather than hiding it in generator locals
            3. Stateful generators are untestable in isolation, uncomposable across pipeline stages, and hide ordering dependencies that survive refactors invisibly
        8. ASYNC GENERATORS - WHEN ASYNC DEF PLUS YIELD EARNS ITS COST
            1. Use async def with yield only when the item-producing logic contains genuine awaitable operations such as async I/O, async database calls, or async network reads
            2. Do not wrap synchronous yielding in async generator form to achieve nominal async compatibility; the protocol overhead is not free and misrepresents the actual work being done
            3. Async generators return AsyncIterator[T]; consumers iterate with async for and must honour the same contract, boundary, resource, and one-shot rules as synchronous generators
1. PROPER CODE ARCHITECTURE PRINCIPLES
    1. SOLID PRINCIPLES
        1. Single Responsibility: Classes should have only one reason to change
        2. Open/Closed: Open for extension, closed for modification
        3. Liskov Substitution: Subtypes must be substitutable for their base types
        4. Interface Segregation: Many small interfaces are better than one large one
        5. Dependency Inversion: Depend on abstractions, not concretions
        6. EXAMPLE:
        **Single Responsibility:**
        ```python
        ❌ BAD:
        class User:
            def save_to_database(self) -> None: ...
            def send_email(self) -> None: ...
            def validate_password(self) -> None: ...

        ✓ GOOD:
        class User:
            pass

        class UserRepository:
            def save(self, user: User) -> None: ...

        class EmailService:
            def send_welcome_email(self, user: User) -> None: ...

        class PasswordValidator:
            def validate(self, password: str) -> bool: ...
        ```
    2. LAYERED ARCHITECTURE
        1. Separate concerns into layers: Data, Domain, Service
        2. Data layer: Pydantic models, database access
        3. Domain layer: Business logic, domain rules
        4. Service layer: Orchestration, coordination
        5. Dependencies flow inward: outer layers depend on inner layers
        6. I/O AT BOUNDARIES, PURE LOGIC IN CORE:
            1. All file reading, API calls, database queries happen at the EDGES (Service layer)
            2. Core logic takes data in and returns data out — no file handles, no network calls
            3. Pure core = trivially testable; I/O-mixed core = mock nightmare
            ```python
            class Evaluator:
                def evaluate(self, model: Model, data: np.ndarray) -> float:
                    return self._compute_metric(model, data)

            class EvaluationPipeline:
                def run(self, model_path: Path, data_path: Path) -> float:
                    model: Model = ModelLoader().load(model_path)
                    data: np.ndarray = DataLoader().load(data_path)
                    return Evaluator().evaluate(model, data)
            ```
        7. EXAMPLE:
        ```python
        class ImageData(BaseModel):
            pixels: np.ndarray
            metadata: dict[str, Any]

        class ImageProcessor:
            def denoise(self, image: ImageData) -> ImageData:
                pass

        class ImageService:
            def __init__(self, processor: ImageProcessor) -> None:
                self._processor: ImageProcessor = processor

            def process_pipeline(self, image: ImageData) -> ImageData:
                return self._processor.denoise(image)
        ```
    3. COMPOSITION OVER INHERITANCE
        1. Prefer composition for HAS-A relationships
        2. Keep inheritance shallow (max 2 levels)
        3. Use composition for complex behavior
        4. Create clear boundaries between components
        5. Use dependency injection for flexible composition
        6. EXAMPLE:
        ```python
        from pydantic import BaseModel, ConfigDict

        class Engine(BaseModel):
            horsepower: int
            fuel_type: str
            model_config = ConfigDict(frozen=True)

            def start(self) -> None:
                print(f"Starting {self.horsepower}hp {self.fuel_type} engine")

        class Transmission(BaseModel):
            gear_count: int
            transmission_type: str
            model_config = ConfigDict(frozen=True)

            def shift(self, gear: int) -> None:
                if 1 <= gear <= self.gear_count:
                    print(f"Shifting to gear {gear}")

        class Car:
            def __init__(self, engine: Engine, transmission: Transmission) -> None:
                self._engine: Engine = engine
                self._transmission: Transmission = transmission

            def start_and_drive(self) -> None:
                self._engine.start()
                self._transmission.shift(1)
        ```
2. ADDITIONAL CRITICAL STANDARDS
    1. ERROR HANDLING AND FAIL FAST
        1. Use specific exception types, never bare `except:`
        2. Create custom exceptions for domain-specific errors
        3. Fail fast with clear error messages that include context
        4. Use assertions for invariants and post-conditions
        5. Error messages MUST include: what went wrong, expected value, received value, debugging hint
        6. Always type exception variables
        7. Clean up resources in finally blocks or use context managers
        8. ERROR HANDLING EXAMPLES:
        ```python
        class ValidationError(Exception):
            pass

        class InsufficientFundsError(Exception):
            def __init__(self, balance: float, amount: float) -> None:
                super().__init__(
                    f"Insufficient funds: balance={balance:.2f}, "
                    f"attempted withdrawal={amount:.2f}. "
                    f"Check account balance before withdrawal."
                )
                self.balance: float = balance
                self.amount: float = amount

        class BankAccount:
            def __init__(self, initial_balance: float) -> None:
                if initial_balance < 0:
                    raise ValidationError(
                        f"Initial balance cannot be negative, got {initial_balance:.2f}"
                    )
                self._balance: float = initial_balance

            def withdraw(self, amount: float) -> None:
                if amount <= 0:
                    raise ValidationError(
                        f"Withdrawal amount must be positive, got {amount:.2f}"
                    )

                if amount > self._balance:
                    raise InsufficientFundsError(self._balance, amount)

                self._balance -= amount

                assert self._balance >= 0, f"Balance went negative: {self._balance}"
        ```
        9. ASSERTIONS FOR INVARIANTS:
        ```python
        class MultiHeadAttention:
            def forward(self, x: torch.Tensor) -> torch.Tensor:
                assert x.dim() == 3, f"Expected 3D tensor, got {x.dim()}D with shape {x.shape}"
                assert not torch.isnan(x).any(), "Input contains NaN values. Check previous layer."

                output: torch.Tensor = self._compute_attention(x)

                assert output.shape == x.shape, (
                    f"Shape mismatch: expected {x.shape}, got {output.shape}. "
                    f"Check attention projection dimensions."
                )

                return output
        ```
        10. PROJECT-LEVEL EXCEPTION HIERARCHY:
            1. Every project MUST have a base exception — all project exceptions inherit from it
            2. `except ProjectBaseError` catches all your errors without catching unrelated system errors
            ```python
            class ProjectBaseError(Exception):
                pass

            class DataLoadError(ProjectBaseError):
                pass

            class ModelArchitectureError(ProjectBaseError):
                pass
            ```
        11. EXCEPTION CHAINING — ALWAYS USE `raise X from Y`:
            1. When catching one exception and raising another, use `from` to preserve the causal chain
            2. Without `from`, the original traceback is lost — debugging becomes archaeology
            ```python
            try:
                data: np.ndarray = np.load(filepath)
            except FileNotFoundError as original_error:
                raise DataLoadError(f"Dataset missing: {filepath}") from original_error
            ```
        12. NEVER EXIT `finally` WITH CONTROL FLOW (PEP 765):
            1. NEVER use `return`, `break`, or `continue` that exits a `finally` block
            2. It silently swallows any active exception — the error just vanishes, no traceback, nothing
            3. Python 3.14 emits `SyntaxWarning` for this — treat it as a hard ban
            4. `finally` is for cleanup ONLY: closing connections, releasing locks, flushing buffers
            ```python
            # ❌ NEVER — return in finally silently kills the active exception
            def load_model(self, path: Path) -> Model:
                try:
                    return Model.load(path)
                except FileNotFoundError:
                    raise ModelNotFoundError(f"No model at {path}")
                finally:
                    return Model.default()  # swallows ModelNotFoundError!

            # ✓ ALWAYS — finally only for cleanup, never for control flow
            def load_model(self, path: Path) -> Model:
                connection: Connection = Connection.open()
                try:
                    return Model.load(path, connection)
                except FileNotFoundError:
                    raise ModelNotFoundError(f"No model at {path}")
                finally:
                    connection.close()  # cleanup only
            ```
    2. TESTING WITH HEREDOC AND ASSERTIONS
        1. Use heredoc for quick sanity checks (no file pollution)
        2. Use assertions in code for invariants and post-conditions
        3. Fail fast - crash immediately on invalid state
        4. No comprehensive unit test files for research code
        5. HEREDOC TESTING PATTERN:
        ```bash
        python <<'EOF'
        from model import MultiHeadAttention
        import torch

        attention = MultiHeadAttention()
        x = torch.randn(2, 10, 512)
        output = attention.forward(x)

        assert output.shape == x.shape, f"Shape mismatch: {output.shape} != {x.shape}"
        assert not torch.isnan(output).any(), "Output contains NaN"

        print(f"✓ Shape: {output.shape}")
        print(f"✓ No NaN values")
        print("✓ Forward pass successful")
        EOF
        ```
    3. PERFORMANCE CONSIDERATIONS
        1. Use generators for large datasets
        2. Cache expensive computations with `@lru_cache`
        3. Use appropriate data structures (set for membership, deque for queues)
        4. Profile before optimizing
        5. Prefer list comprehensions over loops for simple transformations
        6. PERFORMANCE EXAMPLES:
        ```python
        from functools import lru_cache
        from collections import deque
        from typing import Iterator

        class DataProcessor:
            def __init__(self) -> None:
                self._cache: dict[str, Any] = {}
                self._queue: deque[Task] = deque()

            def process_large_file(self, filepath: Path) -> Iterator[ProcessedLine]:
                with open(filepath, 'r') as file:
                    for line_number, line in enumerate(file, 1):
                        if self._should_process_line(line):
                            yield ProcessedLine(line_number, line.strip())

            @lru_cache(maxsize=128)
            def _calculate_expensive_metric(self, value: str) -> float:
                return sum(ord(char) for char in value) / len(value)

            def _should_process_line(self, line: str) -> bool:
                return line.strip() and not line.startswith('#')
        ```
        6. `__slots__` FOR HIGH-VOLUME NON-PYDANTIC CLASSES:
            1. When a non-Pydantic class gets instantiated thousands/millions of times, use `__slots__`
            2. Saves ~40% memory and speeds up attribute access
            3. NOT for Pydantic models (Pydantic handles its own optimization)
            4. Disables dynamic attribute assignment — use surgically
            ```python
            class TokenNode:
                __slots__ = ("_token_id", "_position", "_score")

                def __init__(self, token_id: int, position: int, score: float) -> None:
                    self._token_id: int = token_id
                    self._position: int = position
                    self._score: float = score
            ```
    4. SECURITY CONSIDERATIONS
        1. Never store sensitive data in plain text
        2. Validate all inputs with Pydantic
        3. Use parameterized queries for databases
        4. Implement proper authentication and authorization
        5. Log security events
        6. Use secure random for security-critical randomness
        7. SECURITY EXAMPLES:
        ```python
        import secrets
        import hashlib
        from pydantic import BaseModel, ConfigDict

        class HashedPassword(BaseModel):
            hash: str
            salt: str
            model_config = ConfigDict(frozen=True)

            @classmethod
            def from_plain_password(cls, password: str) -> HashedPassword:
                salt: str = secrets.token_hex(32)
                hash_value: str = cls._hash_with_salt(password, salt)
                return cls(hash=hash_value, salt=salt)

            @staticmethod
            def _hash_with_salt(password: str, salt: str) -> str:
                combined: bytes = (password + salt).encode('utf-8')
                return hashlib.sha256(combined).hexdigest()

            def verify(self, password: str) -> bool:
                expected_hash: str = self._hash_with_salt(password, self.salt)
                return secrets.compare_digest(self.hash, expected_hash)
        ```
    5. DEPENDENCY INJECTION
        1. Constructor injection is preferred
        2. Keep dependencies explicit
        3. Use factories for complex construction
        4. DEPENDENCY INJECTION EXAMPLE:
        ```python
        class EmailSender:
            def send(self, to: str, subject: str, body: str) -> None:
                pass

        class SmtpEmailSender(EmailSender):
            def __init__(self, host: str, port: int) -> None:
                self._host: str = host
                self._port: int = port

            def send(self, to: str, subject: str, body: str) -> None:
                print(f"Sending email via SMTP to {to}")

        class NotificationService:
            def __init__(self, email_sender: EmailSender) -> None:
                self._email_sender: EmailSender = email_sender

            def notify_user(self, user: User, message: str) -> None:
                self._email_sender.send(
                    to=user.email,
                    subject="Notification",
                    body=message
                )
        ```
    6. CONFIGURATION MANAGEMENT AND RUNTIME PARAMETERIZATION
        1. Use Pydantic models for configuration
        2. Validate configuration immediately after parsing or loading
        3. NEVER use environment variables for project runtime configuration
        4. NEVER make experiment behavior depend on hidden shell state such as `DATA_ROOT=...`, `MAX_EPOCHS=...`, or `WANDB_MODE=...`
        5. Environment-variable driven runs are banned because they destroy reproducibility, hide parameters from Git history, make terminal history lie by omission, and create invisible differences between machines
        6. If code needs multiple runtime values, design a real command-line parser and pass those values explicitly through `python` arguments
        7. Parser output MUST be converted into a validated Pydantic CLI/config model before application code uses it
        8. Use config files only when the parameter set is too large for a sane command line; load the config file from an explicit `--config-path` argument
        9. The saved run artifact MUST contain the resolved configuration after parser defaults, CLI overrides, and config-file values have been merged
        10. Secrets are not part of normal research-code runtime configuration. If a real external service requires a secret, pass an explicit secret-file path or credentials object at the boundary and keep that exception isolated from experiment parameters
        11. Provide sensible defaults for local development, but make every important training, evaluation, data, and artifact parameter overrideable through the parser
        12. Make configuration immutable
        13. FORBIDDEN ENVIRONMENT VARIABLE PATTERN:
        ```bash
        DATA_ROOT=/data/LJSpeech-1.1 MAX_EPOCHS=1 BATCH_SIZE=32 python code/baseline.py
        ```
        ```python
        import os
        from pathlib import Path
        from pydantic import BaseModel, ConfigDict

        class TrainingConfig(BaseModel):
            data_root: Path
            max_epochs: int
            batch_size: int
            model_config = ConfigDict(frozen=True)

            @classmethod
            def from_environment(cls) -> TrainingConfig:
                return cls(
                    data_root=Path(os.environ["DATA_ROOT"]),
                    max_epochs=int(os.environ["MAX_EPOCHS"]),
                    batch_size=int(os.environ["BATCH_SIZE"])
                )
        ```
        14. REQUIRED PARSER PATTERN:
        ```bash
        python code/baseline.py --data-root data/LJSpeech-1.1 --max-epochs 1 --batch-size 32
        ```
        ```python
        import argparse
        from pathlib import Path
        from pydantic import BaseModel, ConfigDict, Field

        class TrainingCliConfig(BaseModel):
            data_root: Path
            max_epochs: int = Field(default=1, ge=1)
            batch_size: int = Field(default=32, ge=1)
            model_config = ConfigDict(frozen=True)

        class TrainingCommandLineParser:
            def __init__(self) -> None:
                self._parser: argparse.ArgumentParser = argparse.ArgumentParser(
                    description="Launch the training experiment."
                )
                self._parser.add_argument("--data-root", type=Path, required=True)
                self._parser.add_argument("--max-epochs", type=int, default=1)
                self._parser.add_argument("--batch-size", type=int, default=32)

            def parse(self) -> TrainingCliConfig:
                namespace: argparse.Namespace = self._parser.parse_args()
                return TrainingCliConfig(
                    data_root=namespace.data_root,
                    max_epochs=namespace.max_epochs,
                    batch_size=namespace.batch_size
                )

        class TrainingApplication:
            def __init__(self) -> None:
                self._parser: TrainingCommandLineParser = TrainingCommandLineParser()

            def run(self) -> None:
                configuration: TrainingCliConfig = self._parser.parse()
                trainer: Trainer = Trainer(configuration)
                trainer.run()

        if __name__ == "__main__":
            application: TrainingApplication = TrainingApplication()
            application.run()
        ```
        15. CONFIGURATION EXAMPLE:
        ```python
        import argparse
        from pydantic import BaseModel, ConfigDict, field_validator

        class DatabaseConfig(BaseModel):
            host: str
            port: int
            username: str
            password: str
            database: str
            model_config = ConfigDict(frozen=True)

            @classmethod
            def from_parser_namespace(cls, namespace: argparse.Namespace) -> DatabaseConfig:
                return cls(
                    host=namespace.database_host,
                    port=namespace.database_port,
                    username=namespace.database_username,
                    password=namespace.database_password,
                    database=namespace.database_name
                )

            @property
            def connection_string(self) -> str:
                return f"postgresql://{self.username}:{self.password}@{self.host}:{self.port}/{self.database}"

        class AppConfig(BaseModel):
            database: DatabaseConfig
            debug_mode: bool = False
            max_workers: int = 4
            model_config = ConfigDict(frozen=True)

            @field_validator('max_workers')
            @classmethod
            def validate_max_workers(cls, v: int) -> int:
                if v < 1:
                    raise ValueError(f"max_workers must be at least 1, got {v}")
                return v
        ```
3. CRITICAL: ENFORCEMENT CHECKLIST
    1. Before submitting ANY Python code, verify:
        1. [ ] Python 3.14+ targeted (no `from __future__ import annotations`)
        2. [ ] ALL code is in classes (exception: callbacks/hooks if appropriate)
        3. [ ] Every variable has a type annotation
        4. [ ] Every method has return type annotation
        5. [ ] All `__init__` methods have `-> None`
        6. [ ] No comments or docstrings exist
        7. [ ] All data structures use Pydantic `BaseModel`
        8. [ ] No ALL_CAPS variables
        9. [ ] No Enum - use Literal types instead
        10. [ ] Methods are under 50-100 lines (exception: mathematical algorithms)
        11. [ ] Classes follow single responsibility
        12. [ ] Composition over inheritance (max 2 levels)
        13. [ ] No old-style type imports (List, Dict, etc.)
        14. [ ] All helper methods prefixed with `_`
        15. [ ] Proper error handling with contextual messages
        16. [ ] Clean separation of concerns
        17. [ ] No bare `except:` blocks
        18. [ ] Immutable data (frozen=True) for value objects
        19. [ ] Proper use of composition
        20. [ ] Self-documenting code through naming
        21. [ ] Guard clauses for early returns
        22. [ ] No deep nesting (max 3 levels)
        23. [ ] Dependencies injected, not hardcoded
        24. [ ] Configuration properly managed with immutable Pydantic models
        25. [ ] No environment variables for runtime configuration, experiment parameters, data paths, model paths, or artifact paths
        26. [ ] Multi-parameter execution uses a proper command-line parser plus validated Pydantic CLI/config model, invoked through explicit `python ... --arg value` calls
        27. [ ] Assertions for invariants and post-conditions
        28. [ ] f-strings for all formatting
        29. [ ] Context managers for resources
        30. [ ] No flag arguments
        31. [ ] Use pathlib.Path for all file/directory paths, not strings
        32. [ ] Use @classmethod for factories, avoid @staticmethod
        33. [ ] Multiple return values use Pydantic models, not tuples
        34. [ ] No `Any` imports or annotations; define precise types that reflect actual parameters and return shapes
        35. [ ] `__all__` defined in every module
        36. [ ] No global mutable state at module level
        37. [ ] No mutable default arguments (use `None` sentinel)
        38. [ ] Use `Protocol` for interfaces, not ABC; explicitly inherit Protocols in class declaration
        39. [ ] Method ordering convention followed (init → classmethod → public → property → private → dunder)
        40. [ ] No blank line immediately after any class definition
        41. [ ] Defensive copies for mutable data crossing class boundaries
        42. [ ] `loguru` for logging, no `print()` in production code
        43. [ ] Built-in operations (`any`, `all`, `sum`, `zip`) over manual loops
        44. [ ] Pythonic truthiness for emptiness checks, `is None` for None checks
        45. [ ] I/O at boundaries, pure logic in core
        46. [ ] Project-level exception hierarchy with base exception
        47. [ ] Exception chaining with `raise X from Y`
        48. [ ] `__slots__` for high-volume non-Pydantic classes
        49. [ ] Exhaustive match/case with `Never` + `assert_never`
        50. [ ] PEP 695 generics: `class Foo[T]:` — no `TypeVar`, `Generic`, or `TypeAlias` imports
        51. [ ] `type` statement for type aliases: `type Vector = list[float]`
        52. [ ] `@override` on every method that overrides a parent method or implements a Protocol method
        53. [ ] No `return`/`break`/`continue` exiting `finally` blocks
        54. [ ] `TypeIs` for type narrowing in union checks (not `TypeGuard`)
        55. [ ] `Path.copy()`/`.move()` for file operations — no `shutil` for simple copy/move
        56. [ ] Walrus operator `:=` for compute-and-check patterns (eliminate duplicated calls)
        57. [ ] Abstract container types from `collections.abc`, not `typing`
        58. [ ] No trailing commas anywhere in the codebase
        59. [ ] Pydantic >= 2.13 pinned in dependencies; pydantic-settings >= 2.7 for env-driven config
        60. [ ] No `Field(description="...")` anywhere — same ban as docstrings and hash comments
        61. [ ] `Annotated[Type, StringConstraints(...) | Field(...)]` used for simple constraints (length, range, pattern, ascii_only) — `@field_validator` reserved for cross-field invariants
        62. [ ] Discriminated unions (with `Literal` discriminator + `Discriminator("kind")`) used for variant types — never `Optional` field bags or class hierarchies
        63. [ ] `match/case` over a discriminated union ends with `case unreachable: assert_never(unreachable)` for exhaustive type-checked handling
        64. [ ] `TypeAdapter` used for non-model validation (lists, dicts, unions); instantiated once per class, not per call
        65. [ ] `model_validate_json()` / `TypeAdapter.validate_json()` used for JSON ingest — never `model_validate(json.loads(...))`
        66. [ ] `polymorphic_serialization=True` only applied to legitimate inheritance hierarchies; discriminated unions preferred for variant modeling
        67. [ ] Generators return `Iterator[T]` only when one-shot semantics are correct; public APIs materialize unless streaming is part of the documented contract
        68. [ ] Generators that own a file/socket/connection scope it with `with` inside the generator body; never rely on GC to close
        69. [ ] Generator delegation uses `yield from`, never a manual re-yield loop
        70. [ ] `async def` + `yield` only when item-producing logic genuinely awaits async I/O; not used for nominal async compatibility
        71. [ ] Policy pattern (Protocol-based strategy classes) applied when 3+ growing rules gate the same operation; below the threshold, inline guards remain
