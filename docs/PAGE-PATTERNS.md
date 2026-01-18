# Foundational Page Patterns

Complete page layout templates for common page types.

## Table of Contents

- [Landing Page](#landing-page)
- [Authentication Pages](#authentication-pages)
- [Legal Pages](#legal-pages)
- [Dashboard Layout](#dashboard-layout)

---

## Landing Page

### Full Landing Page Structure

```jsx
"use client";

import { useEffect, useState } from "react";
import {
  Box, Container, Flex, VStack, HStack, Heading, Text,
  Button, Image, Link, SimpleGrid, Badge, List, ListItem, ListIcon,
} from "@chakra-ui/react";
import { motion, useInView } from "framer-motion";
import { Check } from "feather-icons-react";
import PublicNav from "@/components/PublicNav";

// Create motion components
const MotionBox = motion.create(Box);
const MotionVStack = motion.create(VStack);

export default function LandingPage() {
  return (
    <Box bg="#F7F6F3" minH="100vh">
      {/* Navigation */}
      <PublicNav />

      {/* Hero Section */}
      <Box pt="120px" pb="80px">
        <Container maxW="1200px">
          <VStack spacing={8} textAlign="center">
            {/* Badge/Pill */}
            <Badge
              bg="white"
              px={4}
              py={2}
              borderRadius="full"
              border="1px solid #E5E5E5"
              fontSize="sm"
              fontWeight="500"
              color="#1A1A1A"
            >
              Introducing our new feature
            </Badge>

            {/* Main Heading */}
            <Heading
              as="h1"
              fontSize={{ base: "4xl", md: "5xl", lg: "6xl" }}
              fontWeight="bold"
              color="#1A1A1A"
              lineHeight="1.1"
              letterSpacing="-0.02em"
              maxW="900px"
            >
              Your design library,
              <br />
              organized by AI.
            </Heading>

            {/* Subtitle */}
            <Text
              fontSize={{ base: "lg", md: "xl" }}
              color="#6B7280"
              maxW="600px"
            >
              Save, organize, and search your UI design screenshots
              using AI-powered semantic search.
            </Text>

            {/* CTA Buttons */}
            <HStack spacing={4} pt={4}>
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
                _hover={{ bg: "#2A2A2A" }}
              >
                Get Started Free
              </Button>
              <Button
                as="a"
                href="#features"
                variant="secondary"
                size="lg"
                px={8}
                h="56px"
                fontSize="lg"
                borderRadius="full"
              >
                Learn More
              </Button>
            </HStack>
          </VStack>
        </Container>
      </Box>

      {/* Features Section */}
      <Box py={20} bg="white">
        <Container maxW="1200px">
          <VStack spacing={4} textAlign="center" mb={12}>
            <Text
              fontSize="sm"
              fontWeight="bold"
              color="#005EF4"
              textTransform="uppercase"
              letterSpacing="0.05em"
            >
              Features
            </Text>
            <Heading
              fontSize={{ base: "3xl", md: "4xl" }}
              color="#1A1A1A"
            >
              Everything you need
            </Heading>
            <Text fontSize="lg" color="#6B7280" maxW="600px">
              Powerful features to help you work smarter.
            </Text>
          </VStack>

          <SimpleGrid columns={{ base: 1, md: 2, lg: 3 }} spacing={8}>
            {features.map((feature, index) => (
              <FeatureCard key={index} {...feature} />
            ))}
          </SimpleGrid>
        </Container>
      </Box>

      {/* Pricing Section */}
      <Box py={20} bg="#F7F6F3">
        <Container maxW="1200px">
          <VStack spacing={4} textAlign="center" mb={12}>
            <Heading fontSize={{ base: "3xl", md: "4xl" }} color="#1A1A1A">
              Simple, transparent pricing
            </Heading>
            <Text fontSize="lg" color="#6B7280">
              Start free, upgrade when you need to.
            </Text>
          </VStack>

          <SimpleGrid columns={{ base: 1, md: 3 }} spacing={8} maxW="1000px" mx="auto">
            {/* Free Plan */}
            <PricingCard
              name="Free"
              price="0"
              features={["10 uploads/month", "5 searches/month", "Basic support"]}
              buttonText="Get Started"
              buttonHref="/signup"
            />

            {/* Pro Plan */}
            <PricingCard
              name="Pro"
              price="9"
              features={["Unlimited uploads", "Unlimited searches", "Priority support"]}
              buttonText="Upgrade to Pro"
              buttonHref="/signup?plan=pro"
              isPopular
            />

            {/* Team Plan */}
            <PricingCard
              name="Team"
              price="29"
              features={["Everything in Pro", "Shared library", "Admin controls"]}
              buttonText="Contact Sales"
              buttonHref="/contact"
            />
          </SimpleGrid>
        </Container>
      </Box>

      {/* Footer */}
      <Box py={16} bg="white" borderTop="1px solid #E5E5E5">
        <Container maxW="1200px">
          <SimpleGrid columns={{ base: 1, md: 3 }} spacing={8}>
            <VStack align="start">
              <Image src="/Logo.svg" alt="Logo" h="32px" mb={4} />
              <Text color="#6B7280" fontSize="sm">
                Your design library, organized by AI.
              </Text>
            </VStack>

            <VStack align="start" spacing={2}>
              <Text fontWeight="semibold" mb={2}>Product</Text>
              <Link href="#features" color="#6B7280" fontSize="sm">Features</Link>
              <Link href="#pricing" color="#6B7280" fontSize="sm">Pricing</Link>
            </VStack>

            <VStack align="start" spacing={2}>
              <Text fontWeight="semibold" mb={2}>Legal</Text>
              <Link href="/privacy" color="#6B7280" fontSize="sm">Privacy Policy</Link>
              <Link href="/terms" color="#6B7280" fontSize="sm">Terms of Service</Link>
            </VStack>
          </SimpleGrid>
        </Container>
      </Box>
    </Box>
  );
}

// Feature Card Component
function FeatureCard({ icon, title, description }) {
  return (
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
        {icon}
      </Box>
      <Heading size="sm" color="#1A1A1A">{title}</Heading>
      <Text fontSize="sm" color="#6B7280">{description}</Text>
    </VStack>
  );
}

// Pricing Card Component
function PricingCard({ name, price, features, buttonText, buttonHref, isPopular }) {
  return (
    <VStack
      p={6}
      bg={isPopular ? "white" : "#F7F6F3"}
      borderRadius="xl"
      border={isPopular ? "2px solid #1A1A1A" : "1px solid transparent"}
      spacing={4}
      align="stretch"
      position="relative"
    >
      {isPopular && (
        <Badge
          position="absolute"
          top={-3}
          left="50%"
          transform="translateX(-50%)"
          bg="#1A1A1A"
          color="white"
          px={3}
          py={1}
          borderRadius="full"
          fontSize="xs"
        >
          Most Popular
        </Badge>
      )}
      <Text fontWeight="semibold" color="#1A1A1A">{name}</Text>
      <HStack align="baseline">
        <Text fontSize="4xl" fontWeight="bold" color="#1A1A1A">${price}</Text>
        <Text color="#6B7280">/month</Text>
      </HStack>
      <Button
        as="a"
        href={buttonHref}
        w="100%"
        bg={isPopular ? "#1A1A1A" : "#F5F5F5"}
        color={isPopular ? "white" : "#1A1A1A"}
        borderRadius="full"
        _hover={{ bg: isPopular ? "#2A2A2A" : "#EBEBEB" }}
      >
        {buttonText}
      </Button>
      <List spacing={2} pt={4}>
        {features.map((feature, i) => (
          <ListItem key={i} display="flex" alignItems="center" gap={2}>
            <ListIcon as={Check} color="#1A1A1A" />
            <Text fontSize="sm" color="#1A1A1A">{feature}</Text>
          </ListItem>
        ))}
      </List>
    </VStack>
  );
}
```

---

## Authentication Pages

### Login Page

```jsx
"use client";

import { useEffect, useState } from "react";
import {
  Box, Flex, VStack, Heading, Text, Button, Link, Image,
} from "@chakra-ui/react";
import NextLink from "next/link";
import PublicNav from "@/components/PublicNav";

export default function LoginPage() {
  useEffect(() => {
    document.title = "Log In - AppName";
  }, []);

  const [isLoading, setIsLoading] = useState(false);

  const handleFigmaLogin = async () => {
    setIsLoading(true);
    // Auth logic here
  };

  return (
    <Box bg="#F7F6F3" minH="100vh">
      <PublicNav />

      <Flex
        direction="column"
        minH="100vh"
        align="center"
        justify="center"
        pt="80px"
        px={4}
      >
        <Box
          w="100%"
          maxW="400px"
          p={8}
          bg="white"
          borderRadius="xl"
          boxShadow="lg"
        >
          <VStack spacing={6} align="stretch">
            {/* Header */}
            <VStack spacing={2} textAlign="center">
              <Heading size="lg" color="#1A1A1A">
                Welcome back
              </Heading>
              <Text color="#6B7280">
                Sign in to your account to continue
              </Text>
            </VStack>

            {/* OAuth Button */}
            <Button
              onClick={handleFigmaLogin}
              isLoading={isLoading}
              bg="#1A1A1A"
              color="white"
              size="lg"
              h="52px"
              fontSize="md"
              fontWeight="600"
              borderRadius="full"
              leftIcon={<Image src="/figma-logo.svg" alt="Figma" w="16px" h="24px" />}
              _hover={{ bg: "#2A2A2A" }}
            >
              Continue with Figma
            </Button>

            {/* Divider */}
            <Flex align="center" gap={4}>
              <Box flex={1} h="1px" bg="#E5E5E5" />
              <Text fontSize="sm" color="#6B7280">or</Text>
              <Box flex={1} h="1px" bg="#E5E5E5" />
            </Flex>

            {/* Email/Password Form (optional) */}
            {/* Add form fields here if needed */}

            {/* Footer */}
            <Text textAlign="center" fontSize="sm" color="#6B7280">
              Don't have an account?{" "}
              <Link as={NextLink} href="/signup" color="#1751D0" fontWeight="500">
                Sign up
              </Link>
            </Text>
          </VStack>
        </Box>

        {/* Legal Links */}
        <HStack spacing={4} mt={8}>
          <Link href="/terms" fontSize="sm" color="#6B7280" _hover={{ color: "#1A1A1A" }}>
            Terms
          </Link>
          <Link href="/privacy" fontSize="sm" color="#6B7280" _hover={{ color: "#1A1A1A" }}>
            Privacy
          </Link>
        </HStack>
      </Flex>
    </Box>
  );
}
```

### Signup Page

```jsx
"use client";

import { useEffect, useState } from "react";
import {
  Box, Flex, VStack, Heading, Text, Button, Link, Image, HStack,
} from "@chakra-ui/react";
import NextLink from "next/link";
import { Check } from "feather-icons-react";
import PublicNav from "@/components/PublicNav";

export default function SignupPage() {
  useEffect(() => {
    document.title = "Sign Up - AppName";
  }, []);

  const [isLoading, setIsLoading] = useState(false);

  return (
    <Box bg="#F7F6F3" minH="100vh">
      <PublicNav />

      <Flex
        direction="column"
        minH="100vh"
        align="center"
        justify="center"
        pt="80px"
        px={4}
      >
        <Box
          w="100%"
          maxW="400px"
          p={8}
          bg="white"
          borderRadius="xl"
          boxShadow="lg"
        >
          <VStack spacing={6} align="stretch">
            {/* Header */}
            <VStack spacing={2} textAlign="center">
              <Heading size="lg" color="#1A1A1A">
                Create your account
              </Heading>
              <Text color="#6B7280">
                Start your free trial today
              </Text>
            </VStack>

            {/* Benefits */}
            <VStack align="start" spacing={2} py={2}>
              {["Unlimited design saves", "AI-powered search", "Figma integration"].map((benefit) => (
                <HStack key={benefit} spacing={2}>
                  <Check size={16} color="#10B981" />
                  <Text fontSize="sm" color="#1A1A1A">{benefit}</Text>
                </HStack>
              ))}
            </VStack>

            {/* OAuth Button */}
            <Button
              onClick={() => setIsLoading(true)}
              isLoading={isLoading}
              bg="#1A1A1A"
              color="white"
              size="lg"
              h="52px"
              fontSize="md"
              fontWeight="600"
              borderRadius="full"
              leftIcon={<Image src="/figma-logo.svg" alt="Figma" w="16px" h="24px" />}
              _hover={{ bg: "#2A2A2A" }}
            >
              Sign up with Figma
            </Button>

            {/* Footer */}
            <Text textAlign="center" fontSize="sm" color="#6B7280">
              Already have an account?{" "}
              <Link as={NextLink} href="/login" color="#1751D0" fontWeight="500">
                Log in
              </Link>
            </Text>

            {/* Terms */}
            <Text textAlign="center" fontSize="xs" color="#9CA3AF">
              By signing up, you agree to our{" "}
              <Link href="/terms" color="#6B7280">Terms</Link> and{" "}
              <Link href="/privacy" color="#6B7280">Privacy Policy</Link>
            </Text>
          </VStack>
        </Box>
      </Flex>
    </Box>
  );
}
```

---

## Legal Pages

### Privacy Policy / Terms of Service Template

```jsx
"use client";

import { useEffect } from "react";
import {
  Box, Container, Heading, Text, VStack, Link, UnorderedList, ListItem,
} from "@chakra-ui/react";
import NextLink from "next/link";

export default function PrivacyPolicyPage() {
  useEffect(() => {
    document.title = "Privacy Policy - AppName";
  }, []);

  return (
    <Box bg="white" minH="100vh" py={12}>
      <Container maxW="800px">
        <VStack spacing={8} align="stretch">
          {/* Header */}
          <Box>
            <Link
              as={NextLink}
              href="/"
              color="#1751D0"
              fontSize="sm"
              fontWeight="medium"
              mb={4}
              display="inline-block"
            >
              ← Back to Home
            </Link>
            <Heading as="h1" size="xl" color="#1A1A1A" mb={2}>
              Privacy Policy
            </Heading>
            <Text color="#6B7280" fontSize="sm">
              Effective Date: January 1, 2024
            </Text>
          </Box>

          {/* Section Component */}
          <Section title="1. Introduction">
            <Text mb={4}>
              Welcome to AppName. This Privacy Policy explains how we collect,
              use, and protect your information when you use our service.
            </Text>
            <Text>
              By using AppName, you agree to the collection and use of
              information in accordance with this policy.
            </Text>
          </Section>

          <Section title="2. Information We Collect">
            <Text mb={4}>We collect the following types of information:</Text>
            <UnorderedList spacing={2} pl={4}>
              <ListItem>Account information (name, email)</ListItem>
              <ListItem>Usage data (how you interact with our service)</ListItem>
              <ListItem>Content you upload to the platform</ListItem>
            </UnorderedList>
          </Section>

          <Section title="3. How We Use Your Information">
            <Text mb={4}>We use your information to:</Text>
            <UnorderedList spacing={2} pl={4}>
              <ListItem>Provide and maintain our service</ListItem>
              <ListItem>Improve user experience</ListItem>
              <ListItem>Send important updates about your account</ListItem>
            </UnorderedList>
          </Section>

          <Section title="4. Contact Us">
            <Text mb={4}>
              If you have any questions about this Privacy Policy, please contact us:
            </Text>
            <Text fontWeight="semibold">Email:</Text>
            <Text mb={4}>
              <Link href="mailto:support@example.com" color="#1751D0">
                support@example.com
              </Link>
            </Text>
          </Section>
        </VStack>
      </Container>
    </Box>
  );
}

// Reusable Section Component
function Section({ title, children }) {
  return (
    <Box>
      <Heading as="h2" size="md" color="#1A1A1A" mb={4}>
        {title}
      </Heading>
      <Box color="#4B5563" lineHeight="1.7">
        {children}
      </Box>
    </Box>
  );
}
```

---

## Dashboard Layout

### Authenticated Dashboard Page

```jsx
"use client";

import { useEffect, useState } from "react";
import { Box, Flex, Container, VStack, Heading, Text, Spinner } from "@chakra-ui/react";
import { useRouter } from "next/navigation";
import TopNav from "@/components/TopNav";
import { useAuth } from "@/hooks/useAuth";

export default function DashboardPage() {
  const router = useRouter();
  const { user, currentUser, loading, signOut } = useAuth();
  const [searchQuery, setSearchQuery] = useState("");
  const [isSearching, setIsSearching] = useState(false);

  useEffect(() => {
    document.title = "Dashboard - AppName";
  }, []);

  // Redirect if not authenticated
  useEffect(() => {
    if (!loading && !user) {
      router.push("/login");
    }
  }, [user, loading, router]);

  if (loading) {
    return (
      <Flex minH="100vh" align="center" justify="center">
        <Spinner size="xl" color="#0A090B" />
      </Flex>
    );
  }

  const handleSearch = async () => {
    if (!searchQuery.trim()) return;
    setIsSearching(true);
    // Search logic here
    setIsSearching(false);
  };

  return (
    <Box bg="white" minH="100vh">
      {/* Top Navigation */}
      <TopNav
        currentUser={currentUser}
        signOut={signOut}
        searchQuery={searchQuery}
        setSearchQuery={setSearchQuery}
        isSearching={isSearching}
        onSearch={handleSearch}
        onClearSearch={() => setSearchQuery("")}
      />

      {/* Main Content */}
      <Container maxW="1400px" py={8}>
        <VStack spacing={8} align="stretch">
          {/* Page Header */}
          <Flex justify="space-between" align="center">
            <VStack align="start" spacing={1}>
              <Heading size="lg" color="#1A1A1A">
                Dashboard
              </Heading>
              <Text color="#6B7280">
                Welcome back, {currentUser?.name || "User"}
              </Text>
            </VStack>
          </Flex>

          {/* Content Area */}
          <Box>
            {/* Your dashboard content here */}
          </Box>
        </VStack>
      </Container>
    </Box>
  );
}
```

### Settings Page Layout

```jsx
"use client";

import { useEffect } from "react";
import { Box, Container, Flex, Heading, Text, VStack } from "@chakra-ui/react";
import TopNav from "@/components/TopNav";
import SettingsNav from "@/components/SettingsNav";

export default function SettingsPage({ children }) {
  useEffect(() => {
    document.title = "Settings - AppName";
  }, []);

  return (
    <Box bg="white" minH="100vh">
      <TopNav showSearch={false} />

      <Container maxW="1200px" py={8}>
        <Flex gap={8} direction={{ base: "column", md: "row" }}>
          {/* Sidebar Navigation */}
          <Box w={{ base: "100%", md: "200px" }} flexShrink={0}>
            <SettingsNav />
          </Box>

          {/* Main Content */}
          <Box flex={1}>
            <VStack spacing={6} align="stretch">
              {children}
            </VStack>
          </Box>
        </Flex>
      </Container>
    </Box>
  );
}
```

### Settings Subpage Template

```jsx
"use client";

import { useEffect, useState } from "react";
import {
  Box, VStack, Heading, Text, Button, Input, FormControl, FormLabel,
  Divider, useToast,
} from "@chakra-ui/react";

export default function AccountSettingsPage() {
  useEffect(() => {
    document.title = "Account Settings - AppName";
  }, []);

  const toast = useToast();
  const [name, setName] = useState("");
  const [isLoading, setIsLoading] = useState(false);

  const handleSave = async () => {
    setIsLoading(true);
    // Save logic here
    toast({
      title: "Settings saved",
      status: "success",
      duration: 3000,
    });
    setIsLoading(false);
  };

  return (
    <VStack spacing={8} align="stretch">
      {/* Page Header */}
      <Box>
        <Heading size="md" color="#1A1A1A" mb={2}>
          Account Settings
        </Heading>
        <Text color="#6B7280">
          Manage your account information
        </Text>
      </Box>

      <Divider />

      {/* Form Section */}
      <VStack spacing={6} align="stretch" maxW="500px">
        <FormControl>
          <FormLabel fontSize="16px" fontWeight="500" color="#0A090B" mb="6px">
            Display Name
          </FormLabel>
          <Input
            value={name}
            onChange={(e) => setName(e.target.value)}
            placeholder="Enter your name"
            variant="outline"
          />
        </FormControl>

        <Button
          variant="primary"
          onClick={handleSave}
          isLoading={isLoading}
          alignSelf="start"
        >
          Save Changes
        </Button>
      </VStack>

      <Divider />

      {/* Danger Zone */}
      <Box>
        <Heading size="sm" color="#EF4444" mb={4}>
          Danger Zone
        </Heading>
        <Button variant="destructive">
          Delete Account
        </Button>
      </Box>
    </VStack>
  );
}
```
