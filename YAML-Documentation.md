# JSON Schema - Documentation

This documentation describes the structure and properties of the provided JSON schema.

---

## Main Properties

### **Version**
- **Type**: `string`
- **Default Value**: `1.5.0`
- **Description**: Previous versions. YAML-CSS is not retro-compatible.
- **Allowed Values**:
  - `1.0.0`
  - `1.1.0`
  - `1.2.0`
  - `1.3.0`
  - `1.4.0`
  - `1.4.1`
  - `1.5.0`

---

### **Texture**
- **Type**: `object`

#### Properties of **Texture**:

1. **id**:
   - **Type**: `string`

2. **path**:
   - **Type**: `string`

3. **width**:
   - **Type**: `integer`

4. **height**:
   - **Type**: `integer`

5. **mode**:
   - **Type**: `string`
   - **Allowed Values**:
     - `STRETCH`
     - `NINE_SLICE`
     - `TILE`

6. **border**:
   - **Type**: `object`

#### Properties of **border**:
- **top**: `integer`
- **bottom**: `integer`
- **left**: `integer`
- **right**: `integer`

---

### **Textures**
- **Type**: `array`
- **Description**: List of textures.
- **Items**:
  - **Type**: `object`
  - **Required**: `id`
  - **References**: Properties defined in **Texture**.

---

### **SharedProperties**
- **Type**: `object`

#### Properties of **SharedProperties**:

- **backgroundColor**:
  - **Type**: `string`
  - **Default Value**: `transparent`
  - **Description**: Background color in hexadecimal format `#RRGGBB`.

- **backgroundImage**:
  - **Type**: `string`
  - **Default Value**: `transparent`
  - **Description**: Image as the background of an element.

- **backgroundImagePressed**:
  - **Type**: `string`
  - **Default Value**: `transparent`
  - **Description**: Background image when the element is pressed.

- **backgroundImageHover**:
  - **Type**: `string`
  - **Default Value**: `transparent`
  - **Description**: Background image when the cursor hovers over the element.

- **width**:
  - **Type**: `string`
  - **Description**: Size on the X-axis of the element.

- **height**:
  - **Type**: `string`
  - **Description**: Size on the Y-axis of the element.

- **localX**:
  - **Type**: `integer`
  - **Description**: Local X position relative to the global X position of the parent element.

- **localY**:
  - **Type**: `integer`
  - **Description**: Local Y position relative to the global Y position of the parent element.

- **globalX**:
  - **Type**: `integer`
  - **Description**: Global X position.

- **globalY**:
  - **Type**: `integer`
  - **Description**: Global Y position.

- **childrenPlacement**:
  - **Type**: `string`
  - **Allowed Values**:
    - `TOP_LEFT`
    - `BOTTOM_LEFT`
    - `TOP_RIGHT`
    - `BOTTOM_RIGHT`
    - `CENTER`
    - `LEFT`
    - `RIGHT`
    - `TOP`
    - `BOTTOM`
    - `NONE`
    - `CHILD_DECIDE`
  - **Description**: Placement of child nodes relative to their parent node.

- **selfPlacement**:
  - **Type**: `string`
  - **Allowed Values**: (Same values as **childrenPlacement**).

... *(continues with the remaining properties of **SharedProperties** following the same format)* ...

---

### **Select**
- **Type**: `array`
- **Description**: List of **Select** objects.

#### Properties of **Select** elements:

1. **at**:
   - **Type**: `string`
   - **Description**: Value of the `At` attribute.

2. **References**:
   - Includes all properties defined in **SharedProperties**.

---
