# Code Samples: React & TypeScript

## 1. High-Quality React Component

This demonstrates clear props typing, state management, and the placeholder `t()` function for future i18n.

```typescript
// src/components/CounterButton/CounterButton.tsx
import React, { useState } from 'react';
import './CounterButton.css';

// Placeholder for a real i18n library function
const t = (key: string, defaultText: string) => defaultText;

export interface CounterButtonProps {
  /** The initial value for the counter */
  initialValue?: number;
}

export const CounterButton: React.FC<CounterButtonProps> = ({ initialValue = 0 }) => {
  const [count, setCount] = useState(initialValue);

  const handleClick = () => {
    setCount(prevCount => prevCount + 1);
  };

  return (
    <button className="counter-button" onClick={handleClick}>
      {t('counter.button.label', `Count is: ${count}`)}
    </button>
  );
};
```

## 2. Vitest Unit Test

This shows how to test the component's basic functionality and interactions.

```typescript
// src/components/CounterButton/CounterButton.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { CounterButton } from './CounterButton';

describe('CounterButton', () => {
  it('should render with initial value', () => {
    render(<CounterButton initialValue={5} />);
    expect(screen.getByRole('button')).toHaveTextContent('Count is: 5');
  });

  it('should increment count on click', () => {
    render(<CounterButton initialValue={0} />);
    const button = screen.getByRole('button');
    
    expect(button).toHaveTextContent('Count is: 0');
    
    fireEvent.click(button);
    
    expect(button).toHaveTextContent('Count is: 1');
  });
});
```
