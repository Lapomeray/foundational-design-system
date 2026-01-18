# Foundational Component Library

Complete component documentation with copy-paste code snippets for Chakra UI.

## Table of Contents

- [Buttons](#buttons)
- [Form Inputs](#form-inputs)
- [Modals](#modals)
- [Navigation](#navigation)
- [Cards](#cards)
- [Feedback Components](#feedback-components)
- [Data Display](#data-display)

---

## Buttons

### Primary Button

The default call-to-action button with dark background.

```jsx
<Button
  variant="primary"
  size="md"
>
  Get Started
</Button>
```

**Theme Configuration:**
```javascript
primary: {
  bg: "#141414",
  color: "#FFFFFF",
  fontSize: "16px",
  fontWeight: "600",
  borderRadius: "full",
  h: "44px",
  px: "24px",
  _hover: {
    bg: "#2A2A2A",
  },
  _active: {
    bg: "#000000",
  },
  _disabled: {
    bg: "#E5E5E5",
    color: "#7F7D83",
    cursor: "not-allowed",
    opacity: 1,
  },
}
```

### Secondary Button

Light background button for secondary actions.

```jsx
<Button
  variant="secondary"
  size="md"
>
  Cancel
</Button>
```

**Theme Configuration:**
```javascript
secondary: {
  bg: "#F5F5F5",
  color: "#141414",
  fontSize: "16px",
  fontWeight: "600",
  _hover: {
    bg: "#EBEBEB",
  },
  _active: {
    bg: "#E0E0E0",
  },
}
```

### Destructive Button

Red button for dangerous actions like delete.

```jsx
<Button
  variant="destructive"
  size="md"
>
  Delete Account
</Button>
```

**Theme Configuration:**
```javascript
destructive: {
  bg: "#EF4444",
  color: "#FFFFFF",
  fontSize: "16px",
  fontWeight: "600",
  _hover: {
    bg: "#DC2626",
  },
  _active: {
    bg: "#B91C1C",
  },
}
```

### Ghost Button

Transparent button for subtle actions.

```jsx
<Button
  variant="ghost"
>
  Learn More
</Button>
```

### Link Button

Text-style button that looks like a link.

```jsx
<Button
  variant="link"
>
  View Details
</Button>
```

### Button with Icon

```jsx
<Button
  variant="primary"
  leftIcon={<Icon as={Zap} size={16} />}
>
  Upgrade to Pro
</Button>
```

### Full Example: Auth Button

```jsx
<Button
  as="a"
  href="/signup"
  bg="#1A1A1A"
  color="white"
  size="lg"
  px={8}
  h="56px"
  fontSize="lg"
  fontWeight="bold"
  borderRadius="full"
  leftIcon={<Image src="/figma-logo.svg" alt="Figma" w="16px" h="24px" />}
  gap={2}
  _hover={{ bg: "#2A2A2A", textDecoration: "none" }}
>
  Continue with Figma
</Button>
```

---

## Form Inputs

### Text Input

Standard text input with outline variant.

```jsx
<Input
  placeholder="Enter your email"
  variant="outline"
  size="md"
/>
```

**Theme Configuration:**
```javascript
outline: {
  field: {
    bg: "#F5F5F5",
    border: "2px solid",
    borderColor: "transparent",
    borderRadius: "16px",
    color: "#141414",
    fontSize: "16px",
    h: "48px",
    px: "16px",
    _hover: {
      bg: "#EBEBEB",
    },
    _focus: {
      bg: "#F5F5F5",
      borderColor: "#141414",
      boxShadow: "none",
    },
    _placeholder: {
      color: "#7F7D83",
    },
  },
}
```

### Search Input

Rounded input for search functionality.

```jsx
<InputGroup size="lg" w="100%">
  <InputLeftElement pointerEvents="none" h="100%">
    <Search size={20} color="#7F7D83" />
  </InputLeftElement>
  <Input
    placeholder="Search your designs..."
    variant="search"
    h="48px"
    pl="48px"
    pr={searchQuery ? "100px" : "16px"}
  />
  <InputRightElement h="100%" w="auto" pr={2}>
    <Flex align="center" gap={1}>
      {searchQuery && (
        <IconButton
          aria-label="Clear search"
          icon={<X size={18} />}
          size="sm"
          variant="ghost"
          onClick={handleClear}
        />
      )}
      <Button
        onClick={handleSearch}
        isLoading={isSearching}
        bg="#0A090B"
        color="white"
        h="36px"
        px={4}
        borderRadius="full"
        fontSize="14px"
        fontWeight="semibold"
      >
        Search
      </Button>
    </Flex>
  </InputRightElement>
</InputGroup>
```

### Textarea

Multi-line text input.

```jsx
<Textarea
  placeholder="Tell us what's on your mind..."
  minH="150px"
  resize="vertical"
  borderRadius="lg"
  borderColor="#E5E5E5"
  _focus={{ borderColor: "#1A1A1A", boxShadow: "none" }}
  _hover={{ borderColor: "#CCCCCC" }}
/>
```

### Select

Dropdown select input.

```jsx
<Select
  variant="outline"
  placeholder="Select option"
>
  <option value="option1">Option 1</option>
  <option value="option2">Option 2</option>
</Select>
```

### Form with Label

```jsx
<FormControl>
  <FormLabel
    fontSize="16px"
    fontWeight="500"
    color="#0A090B"
    mb="6px"
  >
    Email Address
  </FormLabel>
  <Input
    type="email"
    placeholder="you@example.com"
    variant="outline"
  />
</FormControl>
```

---

## Modals

### Standard Modal

```jsx
<Modal isOpen={isOpen} onClose={onClose} isCentered size="md">
  <ModalOverlay bg="blackAlpha.600" />
  <ModalContent borderRadius="xl" mx={4}>
    <ModalHeader pb={2}>
      <VStack align="start" spacing={1}>
        <Text fontSize="lg" fontWeight="bold" color="#1A1A1A">
          Modal Title
        </Text>
        <Text fontSize="sm" color="#6B7280" fontWeight="normal">
          Modal subtitle or description
        </Text>
      </VStack>
    </ModalHeader>
    <ModalCloseButton />
    <ModalBody>
      {/* Modal content */}
    </ModalBody>
    <ModalFooter gap={3}>
      <Button variant="ghost" onClick={onClose}>
        Cancel
      </Button>
      <Button variant="primary">
        Confirm
      </Button>
    </ModalFooter>
  </ModalContent>
</Modal>
```

### Feedback Modal

Complete feedback form modal with success state.

```jsx
"use client";

import { useState } from "react";
import {
  Modal, ModalOverlay, ModalContent, ModalHeader,
  ModalCloseButton, ModalBody, ModalFooter,
  Button, Textarea, Text, VStack, Link, Box, Icon,
} from "@chakra-ui/react";
import { Check, Mail } from "feather-icons-react";

export default function FeedbackModal({ isOpen, onClose, user }) {
  const [feedback, setFeedback] = useState("");
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [isSubmitted, setIsSubmitted] = useState(false);
  const [error, setError] = useState(null);

  const handleSubmit = async () => {
    if (!feedback.trim()) return;
    setIsSubmitting(true);
    setError(null);

    try {
      const response = await fetch("/api/feedback", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          userId: user?.id,
          feedback: feedback.trim(),
        }),
      });

      if (!response.ok) throw new Error("Failed to submit feedback");
      setIsSubmitted(true);
      setFeedback("");
    } catch (err) {
      setError("Failed to submit feedback. Please try again.");
    } finally {
      setIsSubmitting(false);
    }
  };

  const handleClose = () => {
    setFeedback("");
    setError(null);
    setIsSubmitted(false);
    onClose();
  };

  return (
    <Modal isOpen={isOpen} onClose={handleClose} isCentered size="md">
      <ModalOverlay bg="blackAlpha.600" />
      <ModalContent borderRadius="xl" mx={4}>
        {isSubmitted ? (
          <>
            <ModalBody py={10}>
              <VStack spacing={4} textAlign="center">
                <Box
                  w="64px"
                  h="64px"
                  borderRadius="full"
                  bg="#10B981"
                  display="flex"
                  alignItems="center"
                  justifyContent="center"
                >
                  <Check size={32} color="white" />
                </Box>
                <Text fontSize="xl" fontWeight="bold" color="#1A1A1A">
                  Thank you for your feedback!
                </Text>
              </VStack>
            </ModalBody>
            <ModalFooter justifyContent="center" pb={6}>
              <Button
                onClick={handleClose}
                bg="#1A1A1A"
                color="white"
                borderRadius="full"
                px={8}
                _hover={{ bg: "#2A2A2A" }}
              >
                Close
              </Button>
            </ModalFooter>
          </>
        ) : (
          <>
            <ModalHeader pb={2}>
              <VStack align="start" spacing={1}>
                <Text fontSize="lg" fontWeight="bold" color="#1A1A1A">
                  Share your feedback
                </Text>
                <Text fontSize="sm" color="#6B7280" fontWeight="normal">
                  Help us improve
                </Text>
              </VStack>
            </ModalHeader>
            <ModalCloseButton />
            <ModalBody>
              <VStack spacing={4} align="stretch">
                <Textarea
                  placeholder="Tell us what's on your mind..."
                  value={feedback}
                  onChange={(e) => setFeedback(e.target.value)}
                  minH="150px"
                  resize="vertical"
                  borderRadius="lg"
                  borderColor="#E5E5E5"
                  _focus={{ borderColor: "#1A1A1A", boxShadow: "none" }}
                />
                {error && (
                  <Text color="red.500" fontSize="sm">{error}</Text>
                )}
                <Box bg="#F7F6F3" p={4} borderRadius="lg" display="flex" alignItems="center" gap={3}>
                  <Icon as={Mail} boxSize={5} color="#6B7280" />
                  <Text fontSize="sm" color="#6B7280">
                    You can also email us at{" "}
                    <Link href="mailto:support@example.com" color="#1751D0" fontWeight="medium">
                      support@example.com
                    </Link>
                  </Text>
                </Box>
              </VStack>
            </ModalBody>
            <ModalFooter gap={3}>
              <Button variant="ghost" onClick={handleClose} color="#6B7280">
                Cancel
              </Button>
              <Button
                onClick={handleSubmit}
                isLoading={isSubmitting}
                isDisabled={!feedback.trim()}
                bg="#1A1A1A"
                color="white"
                borderRadius="full"
                px={6}
                _hover={{ bg: "#2A2A2A" }}
                _disabled={{ bg: "#E5E5E5", color: "#7F7D83" }}
              >
                Submit Feedback
              </Button>
            </ModalFooter>
          </>
        )}
      </ModalContent>
    </Modal>
  );
}
```

### Welcome Modal

```jsx
<Modal isOpen={isOpen} onClose={onClose} isCentered size="md" closeOnOverlayClick={false}>
  <ModalOverlay bg="blackAlpha.600" backdropFilter="blur(4px)" />
  <ModalContent borderRadius="2xl" p={2} mx={4}>
    <ModalBody py={8} px={6}>
      <VStack spacing={6} textAlign="center">
        <Text fontSize="2xl" fontWeight="bold" color="#1A1A1A">
          Welcome, {userName}!
        </Text>
        <Text color="#6B7280">
          Your account is ready. Here's how to get started:
        </Text>

        <Box bg="#F7F6F3" p={4} borderRadius="lg" w="100%">
          <VStack align="start" spacing={2}>
            <HStack>
              <Check size={16} color="#10B981" />
              <Text fontSize="sm">Install the Figma plugin</Text>
            </HStack>
            <HStack>
              <Check size={16} color="#10B981" />
              <Text fontSize="sm">Save your first design</Text>
            </HStack>
          </VStack>
        </Box>

        <Button
          w="100%"
          variant="primary"
          onClick={onClose}
        >
          Get Started
        </Button>
      </VStack>
    </ModalBody>
  </ModalContent>
</Modal>
```

---

## Navigation

### Public Navigation (Landing Page)

```jsx
"use client";

import { useEffect, useState } from "react";
import { Flex, Button, Link, Image, Box } from "@chakra-ui/react";
import NextLink from "next/link";

export default function PublicNav() {
  const [scrolled, setScrolled] = useState(false);

  useEffect(() => {
    const handleScroll = () => setScrolled(window.scrollY > 400);
    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, []);

  return (
    <Flex
      as="nav"
      position="fixed"
      top={0}
      left={0}
      right={0}
      zIndex={100}
      px={{ base: 4, md: 8 }}
      py={4}
      bg={scrolled ? "white" : "#F7F6F3"}
      borderBottom={scrolled ? "1px solid #E5E5E5" : "none"}
      transition="all 0.3s ease"
      align="center"
      justify="space-between"
    >
      <Link as={NextLink} href="/">
        <Image src="/Logo.svg" alt="Logo" h="40px" />
      </Link>

      <Flex align="center" gap={4}>
        <Link
          as={NextLink}
          href="/login"
          fontSize="16px"
          fontWeight="500"
          color="#1A1A1A"
          _hover={{ color: "#6B7280" }}
        >
          Login
        </Link>
        <Button
          as={NextLink}
          href="/signup"
          bg="#0A090B"
          color="white"
          borderRadius="8px"
          h="44px"
          px="16px"
          fontWeight="600"
          _hover={{ bg: "#4F4D55" }}
        >
          Get started for free
        </Button>
      </Flex>
    </Flex>
  );
}
```

### Authenticated Top Navigation

```jsx
"use client";

import {
  Flex, Image, Link, Button, Menu, MenuButton, MenuList,
  MenuItem, MenuDivider, Input, InputGroup, InputLeftElement,
  InputRightElement, IconButton, Box, Text, HStack,
} from "@chakra-ui/react";
import { Settings, LogOut, Search, X, Check, Zap } from "feather-icons-react";

export default function TopNav({
  currentUser,
  signOut,
  searchQuery,
  setSearchQuery,
  isSearching,
  onSearch,
  onClearSearch,
}) {
  const getUserInitial = () => {
    return currentUser?.name?.charAt(0).toUpperCase() || "U";
  };

  return (
    <Box as="header" bg="white">
      <Flex px={{ base: 4, md: 6 }} py={4} align="center" justify="space-between">
        {/* Logo */}
        <Link href="/dashboard" flex="0 0 auto">
          <Image src="/Logo.svg" alt="Logo" h={{ base: "40px", md: "48px" }} />
        </Link>

        {/* Search Bar */}
        <Flex flex="1" justify="center" maxW="600px" mx={8} display={{ base: "none", md: "flex" }}>
          <InputGroup size="lg" w="100%">
            <InputLeftElement pointerEvents="none" h="100%">
              <Search size={20} color="#7F7D83" />
            </InputLeftElement>
            <Input
              placeholder="Search your designs..."
              value={searchQuery || ""}
              onChange={(e) => setSearchQuery?.(e.target.value)}
              variant="search"
              h="48px"
              pl="48px"
            />
            <InputRightElement h="100%" w="auto" pr={2}>
              <Button
                onClick={onSearch}
                isLoading={isSearching}
                bg="#0A090B"
                color="white"
                h="36px"
                px={4}
                borderRadius="full"
                fontSize="14px"
                fontWeight="semibold"
              >
                Search
              </Button>
            </InputRightElement>
          </InputGroup>
        </Flex>

        {/* User Menu */}
        <Flex align="center" gap={6}>
          {!currentUser?.stripe_subscription_id && (
            <Button
              as={Link}
              href="/settings/billing"
              variant="primary"
              size="md"
              leftIcon={<Zap size={16} fill="currentColor" />}
            >
              Upgrade to Pro
            </Button>
          )}

          <Menu>
            <MenuButton>
              {currentUser?.avatar ? (
                <Image
                  src={currentUser.avatar}
                  alt="Avatar"
                  w="48px"
                  h="48px"
                  borderRadius="50%"
                  objectFit="cover"
                />
              ) : (
                <Flex
                  w="48px"
                  h="48px"
                  borderRadius="50%"
                  bgGradient="linear(135deg, #667eea 0%, #764ba2 100%)"
                  color="white"
                  align="center"
                  justify="center"
                  fontWeight="600"
                  fontSize="18px"
                >
                  {getUserInitial()}
                </Flex>
              )}
            </MenuButton>
            <MenuList
              minW="240px"
              p={0}
              borderRadius="xl"
              shadow="xl"
              bg="white"
              borderColor="#E5E5E5"
            >
              <MenuItem
                icon={<Settings size={16} />}
                py={3}
                px={4}
                fontWeight="medium"
                _hover={{ bg: "#F5F5F5" }}
              >
                Settings
              </MenuItem>
              <MenuDivider />
              <MenuItem
                icon={<LogOut size={16} />}
                onClick={signOut}
                color="#CC1D1D"
                fontWeight="medium"
                _hover={{ bg: "#F5F5F5" }}
                py={3}
                px={4}
              >
                Log out
              </MenuItem>
            </MenuList>
          </Menu>
        </Flex>
      </Flex>
    </Box>
  );
}
```

### Settings Sidebar Navigation

```jsx
"use client";

import { VStack, HStack, Text, Icon, Link } from "@chakra-ui/react";
import { usePathname } from "next/navigation";
import NextLink from "next/link";
import { User, CreditCard, Menu, Users } from "feather-icons-react";

const navItems = [
  { href: "/settings/account", label: "Account", icon: User },
  { href: "/settings/billing", label: "Billing", icon: CreditCard },
  { href: "/settings/filters", label: "Filters", icon: Menu },
];

export default function SettingsNav({ currentUser }) {
  const pathname = usePathname();

  return (
    <VStack
      as="nav"
      spacing={1}
      align="stretch"
      w={{ base: "100%", md: "200px" }}
    >
      {navItems.map((item) => {
        const isActive = pathname === item.href;
        return (
          <Link
            key={item.href}
            as={NextLink}
            href={item.href}
            display="flex"
            alignItems="center"
            gap={3}
            px={3}
            py={2}
            borderRadius="md"
            bg={isActive ? "#F5F5F5" : "transparent"}
            color={isActive ? "#0A090B" : "#7F7D83"}
            fontWeight={isActive ? "500" : "400"}
            _hover={{
              bg: "#F5F5F5",
              color: "#0A090B",
              textDecoration: "none",
            }}
            transition="all 0.15s ease"
          >
            <Icon as={item.icon} boxSize={5} />
            <Text>{item.label}</Text>
          </Link>
        );
      })}
    </VStack>
  );
}
```

---

## Cards

### Basic Card

```jsx
<Box
  bg="white"
  border="1px solid #E5E5E5"
  borderRadius="8px"
  p={4}
  boxShadow="0px 1px 2px rgba(24, 24, 28, 0.06)"
>
  <Text fontWeight="semibold">Card Title</Text>
  <Text color="#707070" fontSize="sm">Card description</Text>
</Box>
```

### Feature Card (Landing Page)

```jsx
<VStack
  align="start"
  p={6}
  bg="white"
  border="1px solid #E5E7EB"
  borderRadius="lg"
  spacing={4}
  transition="all 0.2s ease"
  _hover={{
    borderColor: "#1A1A1A",
    transform: "translateY(-2px)",
    boxShadow: "lg",
  }}
>
  <Box p={3} bg="#F9FAFB" borderRadius="lg">
    <Icon as={IconComponent} w={6} h={6} color="#005EF4" />
  </Box>
  <Heading size="sm" color="#1A1A1A">
    Feature Title
  </Heading>
  <Text fontSize="sm" color="#6B7280">
    Feature description goes here explaining the benefit.
  </Text>
</VStack>
```

### Stat Card

```jsx
<Box
  flex="1"
  border="1px solid #EFEFEF"
  borderRadius="8px"
  p={4}
  boxShadow="0px 1px 2px rgba(24, 24, 28, 0.06), 0px 0px 2px rgba(24, 24, 28, 0.03)"
>
  <Text fontSize="sm" color="#7F7D83" mb={1}>
    Total Posts
  </Text>
  <Text fontSize="3xl" fontWeight="bold" color="#0A090B">
    {postCount}
  </Text>
</Box>
```

### Pricing Card

```jsx
<VStack
  p={6}
  bg="#F7F6F3"
  borderRadius="xl"
  border={isPopular ? "2px solid #1A1A1A" : "1px solid transparent"}
  spacing={4}
  align="stretch"
>
  {isPopular && (
    <Badge
      bg="#1A1A1A"
      color="white"
      px={3}
      py={1}
      borderRadius="full"
      fontSize="xs"
      alignSelf="start"
    >
      Most Popular
    </Badge>
  )}
  <Heading size="md" color="#1A1A1A">{planName}</Heading>
  <HStack align="baseline">
    <Text fontSize="4xl" fontWeight="bold" color="#1A1A1A">${price}</Text>
    <Text color="#6B7280">/month</Text>
  </HStack>
  <Button
    w="100%"
    variant={isPopular ? "primary" : "secondary"}
  >
    {buttonText}
  </Button>
  <VStack align="start" spacing={2} pt={4}>
    {features.map((feature, i) => (
      <HStack key={i}>
        <Check size={16} color="#1A1A1A" />
        <Text fontSize="sm" color="#1A1A1A">{feature}</Text>
      </HStack>
    ))}
  </VStack>
</VStack>
```

---

## Feedback Components

### Alert/Banner

```jsx
<Box
  bg="#FEF2F2"
  border="1px solid #FECACA"
  borderRadius="md"
  p={4}
  display="flex"
  alignItems="center"
  gap={3}
>
  <Icon as={AlertCircle} color="#DC2626" />
  <Text color="#991B1B" fontSize="sm">
    There was an issue with your payment. Please update your billing information.
  </Text>
  <Link color="#991B1B" fontWeight="medium" ml="auto">
    Manage billing
  </Link>
</Box>
```

### Badge

```jsx
{/* Default */}
<Badge bg="#F1F1F1" color="#0A090B" px={2} py={1} borderRadius="6px" fontSize="14px">
  Default
</Badge>

{/* Success */}
<Badge bg="#10B981" color="white" px={2} py={1} borderRadius="6px" fontSize="14px">
  Active
</Badge>

{/* Danger */}
<Badge bg="#EF4444" color="white" px={2} py={1} borderRadius="6px" fontSize="14px">
  Error
</Badge>

{/* Warning */}
<Badge bg="#EA8901" color="white" px={2} py={1} borderRadius="6px" fontSize="14px">
  Pending
</Badge>
```

### Progress Bar

```jsx
<Progress
  value={60}
  size="sm"
  borderRadius="full"
  bg="#F1F1F1"
  sx={{
    "& > div": {
      bg: "#0A090B",
    },
  }}
/>
```

### Toast Usage

```jsx
import { useToast } from "@chakra-ui/react";

const toast = useToast();

// Success
toast({
  title: "Saved successfully",
  status: "success",
  duration: 3000,
  isClosable: true,
});

// Error
toast({
  title: "Something went wrong",
  description: "Please try again.",
  status: "error",
  duration: 5000,
  isClosable: true,
});
```

### Loading Spinner

```jsx
<Spinner size="md" color="#0A090B" />

{/* With text */}
<HStack>
  <Spinner size="sm" color="#0A090B" />
  <Text color="#7F7D83">Loading...</Text>
</HStack>
```

### Empty State

```jsx
<Center py={20}>
  <VStack spacing={4} textAlign="center">
    <Box
      w="80px"
      h="80px"
      borderRadius="md"
      border="2px dashed #7F7D83"
      display="flex"
      alignItems="center"
      justifyContent="center"
    >
      <Plus size={32} color="#7F7D83" />
    </Box>
    <Text fontSize="xl" fontWeight="semibold" color="#0A090B">
      No items yet
    </Text>
    <Text color="#7F7D83" maxW="320px">
      Get started by adding your first item.
    </Text>
    <Button variant="primary" mt={4}>
      Add Item
    </Button>
  </VStack>
</Center>
```

---

## Data Display

### Avatar

```jsx
{/* With Image */}
<Image
  src={user.avatar}
  alt={user.name}
  w="48px"
  h="48px"
  borderRadius="50%"
  objectFit="cover"
/>

{/* Fallback with Initials */}
<Flex
  w="48px"
  h="48px"
  borderRadius="50%"
  bgGradient="linear(135deg, #667eea 0%, #764ba2 100%)"
  color="white"
  align="center"
  justify="center"
  fontWeight="600"
  fontSize="18px"
>
  {user.name.charAt(0).toUpperCase()}
</Flex>

{/* Small Avatar */}
<Flex
  w="32px"
  h="32px"
  borderRadius="full"
  bg="#E5E5E5"
  color="#0A090B"
  align="center"
  justify="center"
  fontWeight="600"
  fontSize="12px"
>
  {initials}
</Flex>
```

### Dropdown Menu

```jsx
<Menu>
  <MenuButton
    as={Button}
    rightIcon={<ChevronDown size={16} />}
    variant="secondary"
  >
    Actions
  </MenuButton>
  <MenuList
    minW="200px"
    borderRadius="md"
    shadow="lg"
    border="1px solid #E5E5E5"
  >
    <MenuItem
      icon={<Edit size={16} />}
      _hover={{ bg: "#F5F5F5" }}
    >
      Edit
    </MenuItem>
    <MenuItem
      icon={<Copy size={16} />}
      _hover={{ bg: "#F5F5F5" }}
    >
      Duplicate
    </MenuItem>
    <MenuDivider />
    <MenuItem
      icon={<Trash size={16} />}
      color="#EF4444"
      _hover={{ bg: "#FEF2F2" }}
    >
      Delete
    </MenuItem>
  </MenuList>
</Menu>
```

### Tooltip

```jsx
<Tooltip
  label="This is a tooltip"
  bg="#0A090B"
  color="white"
  fontSize="sm"
  px={3}
  py={2}
  borderRadius="6px"
>
  <IconButton
    icon={<Info size={16} />}
    variant="ghost"
    aria-label="More info"
  />
</Tooltip>
```
